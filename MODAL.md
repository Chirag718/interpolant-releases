# Running the guard on Modal

For a team whose agents already run on Modal (Linux, x86-64). Everything here
uses the installed wheel and the documented interface in
[`CUSTOMER_INTERFACE.md`](CUSTOMER_INTERFACE.md); nothing here needs this
repository.

Two shapes. The choice between them is about **egress**, not convenience, so
the one that actually restricts an agent comes first.

---

## 1. The guard as its own service, the agent in its own container

**[works today]** The deployment to use. It is the only one that can hold an
agent to zero egress, for a reason worth understanding rather than
working around: in one container the agent and the guard share a network
namespace and therefore **one outbound policy**, and the guard has to reach
Google. So a sidecar guard is an accurate record of what the agent did through
it, and not a restraint on what else the agent could reach.

Two containers separate those: the agent's policy allows the guard and nothing
else, and the guard's allows the providers and nothing else.

```python
import modal

app = modal.App("guarded-agents")
image = (
    modal.Image.debian_slim(python_version="3.12")
    .pip_install("interpolant")
    .add_local_dir("policies", "/policies")
)

# --- the guard: its own service -------------------------------------------
@app.function(
    image=image,
    secrets=[modal.Secret.from_name("interpolant-host-key"),     # signs task tokens
             modal.Secret.from_name("interpolant-client-token"), # GUARD_CLIENT_TOKEN
             modal.Secret.from_name("provider-credentials")],    # GUARD_CRED_*
    min_containers=1,
)
@modal.web_server(8080, startup_timeout=60)
def guard():
    import os, json, pathlib, subprocess
    work = pathlib.Path("/tmp/guard"); (work / ".interpolant").mkdir(parents=True, exist_ok=True)
    key = work / ".interpolant/host.key"
    key.write_text(os.environ["INTERPOLANT_HOST_KEY_HEX"]); key.chmod(0o600)
    (work / ".interpolant/guard.json").write_text(json.dumps({
        "policies_dir": "/policies",
        "tenant": "your-tenant",
        "scope": "your-workflow.scope.json",
        "host_key_file": str(key),
        "task_token_file": str(work / ".interpolant/task.token"),
        "log": "/logs/decisions.jsonl",        # a modal.Volume; see below
        "ledger": "/logs/approvals.ledger",
        "mode": "shadow",
        "listen": "0.0.0.0:8080",              # <- serves the other container
    }, indent=2))
    subprocess.Popen(["interpolant-guard-http", "--config",
                      str(work / ".interpolant/guard.json")], cwd=work)
```

`listen` off loopback makes the guard **require** `GUARD_CLIENT_TOKEN`; it
refuses to start without one, and answers `401` to any request that does not
carry `Authorization: Bearer $GUARD_CLIENT_TOKEN`. That token only grants the
right to ask — the policy still decides every request — and it is not a
substitute for the network rules in §3, which are what stop anything else
reaching the address at all.

The agent's container then gets `INTERPOLANT_URL` pointing at the guard's web
endpoint and the same client token, and **no provider credential at all**.

### Keep the log

A container filesystem is thrown away. Put `log` and `ledger` on a
`modal.Volume` so the record outlives the run, and record the chain head that
`interpolant-logcheck` prints somewhere the guard cannot write: a later run
whose chain holds but does not continue from it means the file was rewritten.

### One guard, one task

A guard is bound to the token it reads at start-up, so a single long-lived
guard container does **not** serve many jobs today. Run one guard per job, or
keep the service and write a fresh token per job — see
[`CUSTOMER_INTERFACE.md` §5](CUSTOMER_INTERFACE.md#5-pass-the-tasks-context).
Multi-task guards are not built; do not design around them.

---

## 2. Alongside the agent, in the same container

**[works today, and cannot restrict egress]** Simpler, and right for a first
look at what a policy would do — not for containing an agent. Everything in
§1's warning applies: the agent shares the guard's outbound policy, so
whatever the guard can reach, the agent can reach directly, and the guard is a
record rather than a control. `interpolant doctor` says exactly this, which is
why it warns about open egress even when nothing is misconfigured.

```python
import modal

image = (
    modal.Image.debian_slim(python_version="3.12")
    .pip_install("interpolant")                 # or .add_local_file(<your wheel>)
    .add_local_dir("policies", "/policies")     # your ceiling, policy and scope
)

app = modal.App("agent-with-guard")

@app.function(
    image=image,
    secrets=[modal.Secret.from_name("interpolant-host-key"),
             modal.Secret.from_name("provider-credentials")],
)
def run_job(account_id: str):
    import os, json, pathlib, subprocess
    work = pathlib.Path("/tmp/job"); (work / ".interpolant").mkdir(parents=True, exist_ok=True)

    # The host key signs task tokens. It comes from a Modal Secret, never from
    # the image: an image layer is readable by anything that can pull it.
    key = work / ".interpolant/host.key"
    key.write_text(os.environ["INTERPOLANT_HOST_KEY_HEX"])
    key.chmod(0o600)

    (work / ".interpolant/guard.json").write_text(json.dumps({
        "policies_dir": "/policies",
        "tenant": "your-tenant",
        "scope": "your-workflow.scope.json",
        "host_key_file": str(key),
        "task_token_file": str(work / ".interpolant/task.token"),
        "log": str(work / ".interpolant/decisions.jsonl"),
        "ledger": str(work / ".interpolant/approvals.ledger"),
        "mode": "shadow",            # start here. See CUSTOMER_INTERFACE §7
    }, indent=2))

    # `run` mints this job's token, starts the guard, and passes the agent
    # INTERPOLANT_URL. The agent never receives a provider credential: the
    # guard holds it and the agent only ever gets a URL on loopback.
    subprocess.run(
        ["interpolant", "run", "--scope", f"account_id={account_id}",
         "--", "python", "/app/agent.py"],
        cwd=work, check=True,
    )
```

Notes that matter:

* **Start in `"mode": "shadow"`.** Nothing is blocked and everything is
  recorded, so the first run tells you what the policy *would* have done
  before it does it. Switching to `"enforce"` is one field.
* **The log is a container filesystem**, which Modal throws away. Put
  `log` and `ledger` on a `modal.Volume` if you want to keep them, or ship the
  lines to your own store. The chain head in `interpolant-logcheck`'s output is
  what tells you later whether a kept copy is complete.
* **One guard, one task.** A guard is bound to the token it reads at start-up.
  One Modal function invocation per job is the natural fit; a long-lived
  container serving many jobs is not, today.

---

## 3. Restricting an agent's network access

Modal's current mechanism is an **outbound policy** built from routes, where
the last route is a block-everything default. See
[Sandbox networking](https://modal.com/docs/guide/sandbox-networking) and the
[outbound-policy migration guide](https://modal.com/docs/guide/migrate-outbound-policy)
— Modal deprecated the older `outbound_cidr_allowlist` and
`outbound_domain_allowlist` parameters, so check the current signature there
rather than copying an example from elsewhere.

The shape to aim for, with the two containers of §1:

| Container | Outbound policy |
|---|---|
| the agent's | the guard's address only, then `OutboundRoute.any().block()` |
| the guard's | the providers it holds credentials for, then `any().block()` |

`block_network=True` blocks everything and **cannot be combined with an
outbound policy**, so it is for an agent that needs no network at all —
including no guard.

### Check the config rather than read it

`interpolant-sandboxcheck` reads a sandbox's launch configuration and says what is wrong
with it. It **fails closed**: a key it does not know is a finding, because a
key it does not understand may be another way out, and credential-shaped
environment variable names are findings too.

```bash
interpolant-sandboxcheck --guard 10.0.0.5/32 sandbox.json
```

```json
{"provider": "modal",
 "outbound_policy": [{"ip": "10.0.0.5/32", "action": "allow"},
                     {"any": true, "action": "block"}],
 "secrets": [],
 "env": {"INTERPOLANT_URL": "http://10.0.0.5:8080"}}
```

What it catches that a reading would not: a policy whose **last** route blocks
something specific rather than everything (so whatever it does not name is
allowed), an allowed destination that is not the guard, an allowed *domain*
the agent could dial directly, `block_network` and `outbound_policy` together
— a pair Modal refuses — and both generations of the allowlist set at once,
where which one applies depends on the SDK version.

A PASS means only that it found nothing in what it checks — not that the
sandbox has no other way out. It exits 0 on a pass and 1 on findings, so it
drops into CI as a gate on the config you deploy.

What this buys, stated honestly: an agent that cannot open a socket to
anywhere but the guard cannot send what it read somewhere else. Without it,
the guard decides what an agent may *do through it* and records the answer,
and an agent that reads a file can still post it anywhere. Both are worth
having; only the first is a control.

---

## 3a. The caller token, end to end

`interpolant init` generates one into `.interpolant/client.token`, owner-only,
beside the host key. You do not invent or paste a value: you copy that file
into two Modal Secrets and both containers read it from the environment.

```bash
# once, from the project `init` set up
modal secret create interpolant-client-token \
    GUARD_CLIENT_TOKEN="$(cat .interpolant/client.token)"

modal secret create interpolant-host-key \
    INTERPOLANT_HOST_KEY_HEX="$(cat .interpolant/host.key)"
```

Then attach the client token to **both** functions — the guard requires it,
and the agent presents it:

```python
@app.function(secrets=[modal.Secret.from_name("interpolant-client-token"),
                       modal.Secret.from_name("interpolant-host-key"),
                       modal.Secret.from_name("provider-credentials")])
@modal.web_server(8080)
def guard(): ...          # requires Authorization: Bearer $GUARD_CLIENT_TOKEN

@app.function(secrets=[modal.Secret.from_name("interpolant-client-token")])
def agent():              # presents it; holds no provider credential
    import os, httpx
    r = httpx.get(os.environ["INTERPOLANT_URL"] + "/drive/files/clients/acme/report.txt",
                  headers={"Authorization": "Bearer " + os.environ["GUARD_CLIENT_TOKEN"]})
```

Note which secrets go where. The agent gets the **client token only**. The
host key and the provider credentials go to the guard alone: the host key
signs task tokens, so anything holding it can mint a token for any scope, and
`provider-credentials` is what the whole arrangement exists to keep away from
the agent.

A guard started with no `listen`, on loopback, needs none of this.

If you rotate the token, update the secret and restart both: the guard reads
it once at start-up.

---

## 4. Credentials

The guard holds every credential; agents never receive them. On Modal:

* provider tokens and the host key come from **`modal.Secret`**, never from
  the image and never from the repository;
* the guard reads a provider token from `GUARD_CRED_<host with dots as
  underscores>` — so `GUARD_CRED_drivemcp_googleapis_com`;
* the host key goes in a `0600` file, as above. `GUARD_HOST_KEY_HEX` also
  works and `interpolant doctor` will tell you it is in use.

Or, better, from a **self-hosted Nango** in your own environment, which does
the sign-in, stores a token per end customer and refreshes it — see
[`CUSTOMER_INTERFACE.md` §8b](CUSTOMER_INTERFACE.md#8b-credentials-from-a-self-hosted-nango).
Two things that matter specifically here:

* **Egress.** The guard opens an outbound connection to your Nango at
  start-up. If you have locked the guard's egress down to the provider hosts,
  add Nango's — or run it beside the guard, where the guard accepts a
  plaintext `http://127.0.0.1:...` and nothing leaves the host.
* **`NANGO_SECRET_KEY` is a Modal Secret, given to the guard's function and
  not to the agent's.** `interpolant run` strips it from the agent's
  environment on the direct path, but if your deployment starts the guard and
  the agent as separate functions, only the guard's needs it. It is wider
  than any single provider token: it fetches all of them.

Without Nango, `GUARD_CRED_*` is an access token you obtained some other way
and nothing refreshes it. Either way the guard fetches once at start-up. See
[`CUSTOMER_INTERFACE.md` §9](CUSTOMER_INTERFACE.md#9-real-connectors).

**Google's Workspace MCP servers do not accept service accounts with
domain-wide delegation.** Those accounts cannot be marked as agentic in Google
Auth Platform → Clients, and the servers reject clients that are not. If your
platform signs in as a service account and impersonates users — the normal
design for an agent company — that design does not reach these servers at all,
and you need **user-delegated OAuth per customer** instead. This is a
provider-side constraint, not a guard limitation, and it is worth settling
before a pilot rather than during one.

---

## 5. Checking an install

```bash
interpolant doctor            # the environment a guard will start in
```

`doctor` exits non-zero if anything would stop a guard starting, and warns
about things that are not broken but are worth knowing — open egress among
them. To check the whole installation rather than one project, run
`sdk/python/scripts/verify_install.sh` from a checkout; it uses nothing but
the installed wheel and makes a real decision on a real request.
