# Running the guard on Modal

For a team whose agents already run on Modal (Linux, x86-64). Everything here
uses the installed wheel and the documented interface in
[`CUSTOMER_INTERFACE.md`](CUSTOMER_INTERFACE.md); nothing here needs this
repository.

Two shapes. The choice between them is about **egress**, not convenience, so
the one that actually restricts an agent comes first.

> **Read this before choosing: an agent in a Modal Function cannot be
> restricted.** Modal's egress controls -- `outbound_policy`, `block_network`,
> the deprecated allowlists -- are parameters of **`modal.Sandbox`**, and
> Modal's reference documents no equivalent on `@app.function`. An earlier
> version of this page recommended two Functions *and* told you to put an
> outbound policy on one of them. Those do not compose, and the design partner
> who tried it was right to say so. If you need the agent held to the guard,
> **the agent runs in a Sandbox.** If it runs in a Function, the guard is an
> accurate record of what the agent did through it and **not** a restraint on
> what else it could reach -- which may be a fine trade, but make it knowingly.

---

## 1. The agent in a restricted Sandbox, the guard as its own service

**[works today, and is the only shape that restricts the agent]**

The asymmetry is the whole design: **you restrict the part you do not trust.**
The agent is the untrusted party, so it runs in a Sandbox whose outbound
policy allows exactly one destination -- the guard -- and blocks everything
else. The guard is your own program holding your own credentials, so it runs
as an ordinary service and its egress does not have to be fenced for the
agent's containment to hold.

In one container the agent and the guard would share a network namespace and
therefore one policy, and the guard has to reach Google; two containers
separate those.

```python
import modal

app = modal.App("guarded-agents")
image = (
    modal.Image.debian_slim(python_version="3.12")
    # The wheel is a release asset, not a PyPI package. One line, no
    # toolchain; `manylinux_2_28` covers every current Modal image.
    .pip_install("https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-manylinux_2_28_x86_64.whl")
    .add_local_dir("policies", "/policies")
)

# --- the guard: its own service -------------------------------------------
@app.function(
    image=image,
    secrets=[modal.Secret.from_name("interpolant-host-key"),     # signs task tokens
             modal.Secret.from_name("interpolant-client-token"), # GUARD_CLIENT_TOKEN
             # Every provider credential, and every credential a proxied MCP
             # server needs. They are attached HERE and nowhere else: this is
             # the container the agent cannot reach into.
             modal.Secret.from_name("provider-credentials")],    # GUARD_CRED_*, server tokens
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

### Not one credential in the agent's container

The secrets above are attached to the **guard's** function. The agent's
Sandbox below is given one thing: `GUARD_CLIENT_TOKEN`, which buys the right
to *ask*. It has no provider token, no server token, no approver token, and no
host key — with the host key it could mint a task token for any scope it liked
and then pass every check honestly, and with the approver token it could
approve its own held actions (§3b).

If the guard proxies MCP servers of yours, write each server's credential in
`guard.json` as **`$env:NAME`**, never as the value
([CUSTOMER_INTERFACE §9a](CUSTOMER_INTERFACE.md#9a-run-an-mcp-server-behind-the-guard-stdio)).
The secret then lives in the Modal Secret attached to this function, the
guard reads it from its own environment at start-up, and `guard.json` — which
travels in the image and is readable by anything that can read the image —
holds only the name. `interpolant doctor` reports a credential written into
that file as `BAD`.

```json
"servers": {
  "github": {
    "command": "/usr/local/bin/github-mcp-server",
    "args": ["stdio"],
    "env": {"GITHUB_PERSONAL_ACCESS_TOKEN": "$env:GITHUB_TOKEN"}
  }
}
```

Modal also mounts a secret as a file if you would rather
(`$file:/run/secrets/...`); the guard refuses a secret file that is readable
by anything but its owner.

### The agent: a Sandbox that can reach the guard and nothing else

This is the half that does the restraining, and it is a Sandbox precisely
because a Function cannot carry an outbound policy.

```python
@app.function(image=image, secrets=[modal.Secret.from_name("interpolant-client-token")])
def run_one_job(task: str):
    import modal

    # The guard's own web endpoint. Public, and that is what the client token
    # is for -- see section 3a. The agent gets the token and NO provider
    # credential of any kind.
    guard_url = guard.get_web_url()                     # https://<org>--...modal.run
    guard_host = guard_url.removeprefix("https://").split("/")[0]

    sb = modal.Sandbox.create(
        "python", "/agent/agent.py",
        app=app,
        image=agent_image,
        # THE RESTRAINT. One destination, matched by SNI, then everything
        # else blocked. Under a terminating `any().block()` a name cannot even
        # be resolved unless a route mentions it, so this is also a DNS fence.
        outbound_policy=modal.OutboundPolicy(
            routes=[
                modal.OutboundRoute.tls(domains=[guard_host]),
                modal.OutboundRoute.any().block(),
            ],
        ),
        secrets=[modal.Secret.from_name("interpolant-client-token")],
        # The agent is told where the guard is; it is given nothing to reach
        # a provider with.
        env={"INTERPOLANT_URL": guard_url, "INTERPOLANT_TASK": task},
    )
    sb.wait()
```

Check the API against
[Modal's outbound-policy guide](https://modal.com/docs/guide/outbound-policies)
before you copy this: `outbound_cidr_allowlist` and `outbound_domain_allowlist`
are deprecated in favour of `outbound_policy`, and
`modal.experimental.OutboundPolicy` is documented for removal in SDK 1.8.0.

**What this does and does not prove.** The agent can open exactly one
destination. It still has whatever the guard will do for it -- that is the
policy's job, not the network's -- and the guard's own egress is unrestricted,
because the guard is your program holding your credentials rather than the
thing being contained. If you want the guard fenced too, run it in a Sandbox
as well (section 1a).

### 1a. Both in Sandboxes, if the guard must be fenced too

Run the guard as a Sandbox entrypoint with `encrypted_ports=[8080]`, read its
address from `sb.tunnels()[8080].url`, and name that host in the agent's TLS
route. Modal documents `inbound_cidr_allowlist` to limit who may connect --
note that it is **not enforced on `unencrypted_ports`**, so use
`encrypted_ports`. The guard's own policy then allows the providers it holds
credentials for and blocks the rest.

The cost is that the guard's address is a tunnel hostname rather than a
private one: between two *Sandboxes*, connections to private and link-local
ranges are dropped whatever the routes say, so guard traffic leaves and
re-enters over a public hostname. The client token and the policy are what
protect it, not the network's shape. §1b avoids the public hostname entirely,
at the price of an alpha API.

### 1b. The guard as a Sidecar, if you can live with an alpha API

**[the tightest shape Modal documents, and the newest]** A Sandbox can be
created with **Sidecars**: further containers on an internal bridge network,
each reachable from the main container *by name*, with the hostnames written
into `/etc/hosts`. Two things Modal documents about them matter here, and they
are exactly the two this page previously said were missing:

* **Traffic between the main container and a Sidecar is not subject to the
  Sandbox's `OutboundPolicy`.** So the agent can reach the guard under a
  terminating `any().block()` with no route naming it -- the allowlist is
  empty, and the only thing the agent can reach is the guard.
* **A Sidecar's own outbound traffic is its own.** The guard reaches Google
  without the agent's fence applying to it, and without a public hostname for
  the agent to dial.

A Sidecar is isolated from the main container by the same boundary as a
separate Sandbox (gVisor or a VM, by runtime), so this is not "both in one
container" with a nicer name.

```python
# The guard runs as a Sidecar named `guard`; the agent reaches it at
# http://guard:8080 over the internal bridge, and nothing else at all.
sb = modal.Sandbox.create(
    "python", "/agent/agent.py",
    app=app,
    image=agent_image,
    outbound_policy=modal.OutboundPolicy(routes=[modal.OutboundRoute.any().block()]),
    secrets=[modal.Secret.from_name("interpolant-client-token")],
    env={"INTERPOLANT_URL": "http://guard:8080"},
    # Check the current signature: the Sidecar API is in public alpha and
    # named `modal.experimental` in some SDK versions.
    sidecars=[modal.Sidecar(name="guard", image=image, ...)],
)
```

The guard is off loopback here, so `GUARD_CLIENT_TOKEN` is required exactly as
in §1, and the bridge is a network the agent shares with the guard rather than
a private channel to it: the token and the policy are still what protect the
guard, not the shape.

**The caveat is the API, not the shape.** Modal describes Sidecars as public
alpha and experimental, and the parameter names above are from the guide
rather than from a run of ours. Read
[Sandbox Sidecars](https://modal.com/docs/guide/sandbox-sidecars) and check the
signature before you build on it. If you want no alpha in the path, use §1:
the cost is one public hostname in the agent's allowlist.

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
    .pip_install("https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-manylinux_2_28_x86_64.whl")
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

* **Credentials: `interpolant run` keeps them out of the agent here.** This
  is the direct path, where the guard is the parent, so `run` removes
  `GUARD_CRED_*`, the host key, `NANGO_SECRET_KEY` and every variable a
  server's `env` block reads with `$env:` from the agent's environment before
  starting it, and prints what it kept out. That is the one thing this shape
  *does* contain. It still cannot restrict the agent's network, so an agent
  that reads a record can still post it elsewhere.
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

**An outbound policy is a `modal.Sandbox` parameter.** Modal's reference
documents no egress control on `@app.function` at all -- not `outbound_policy`,
not `block_network`, not the deprecated allowlists. So the table below applies
only to containers that are Sandboxes, and that is why §1 puts the agent in
one.

| Container | Must be | Outbound policy |
|---|---|---|
| the agent's | a **Sandbox** | the guard's host only, then `OutboundRoute.any().block()` |
| the guard's | a Function *or* a Sandbox | unrestricted is acceptable -- it is your program holding your credentials. Fence it (§1a) if you want to, with the providers it holds credentials for, then `any().block()` |

If the agent must run in a Function for some other reason, say so to
yourself plainly: **its network is not restricted and cannot be.** The guard
still decides every request that comes through it, every decision is still on
the hash chain, and the agent still holds no credential -- which is most of
the value -- but nothing stops it opening a socket somewhere else. The
credential boundary holds; the network boundary does not exist.

`block_network=True` blocks everything and **cannot be combined with an
outbound policy**, so it is for an agent that needs no network at all --
including no guard. It is also irrevocable for that Sandbox's lifetime.

### What Modal does not document, and what we have not tested

Three things, stated because designing around a guess is worse than designing
around a gap:

* **Whether a policy affects loopback.** Modal says private and reserved
  ranges "stay blocked, whatever the routes say", and separately that a policy
  governs traffic "to destinations outside of Modal". Nothing distinguishes
  `127.0.0.1` inside the container from egress leaving it. So the sidecar
  shape of §2 **inside a restricted Sandbox** may or may not work. Test it
  before you rely on it.
* **Whether two long-lived processes in one Sandbox share localhost.** Modal
  documents `sb.exec(...)` and a long-lived entrypoint, but neither
  concurrent `exec` nor a shared network namespace between those processes.
* **A private container-to-container address between a Sandbox and a
  *Function*.** Not documented; between a Sandbox and its own **Sidecars** it
  now is (§1b), on an internal bridge with name-based addressing. For anything
  else the only documented addresses are public tunnel hostnames.

A Modal **Proxy** gives static egress IPs and works with both Functions and
Sandboxes, but it is for reaching *your* network from Modal, not for one
container reaching another, and it is a Team/Enterprise feature.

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
 "secrets": ["interpolant-client-token"],
 "env": {"INTERPOLANT_URL": "http://10.0.0.5:8080"}}
```

**The caller token is the only secret it accepts on the agent.** A guard off
loopback refuses to start without `GUARD_CLIENT_TOKEN` and answers `401` to a
caller that does not present it, so the agent needs exactly that one and
nothing else; any other secret attached to the agent's sandbox is a finding.
It is recognised by a name holding `client-token`, which is a real limit worth
stating: this reads a launch configuration, not the secret it names.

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
host key, the approver token (§3b) and the provider credentials go to the
guard alone: the host key
signs task tokens, so anything holding it can mint a token for any scope, and
`provider-credentials` is what the whole arrangement exists to keep away from
the agent.

A guard started with no `listen`, on loopback, needs none of this.

If you rotate the token, update the secret and restart both: the guard reads
it once at start-up.

---

## 3b. Answering a held action, where there is no terminal

An action your policy holds waits for a person. In a Modal container there is
no terminal to ask, so until 0.2.3 a held action in the cloud could not be
answered by anybody: the guard reported `ENFORCING`, the agent waited, and
nothing could say yes. (The demo's live run found exactly this.)

Give the guard an approvals door. Its token is **a third secret**, and a
separate one on purpose: the agent holds `GUARD_CLIENT_TOKEN`, and if the two
were one token the agent could approve its own held actions.

```bash
modal secret create interpolant-approver-token \
    INTERPOLANT_APPROVER_TOKEN="$(cat .interpolant/approver.token)"
```

In `guard.json`, in the **guard's** image:

```json
"approvals": {"listen": "127.0.0.1:8781", "token": "$env:INTERPOLANT_APPROVER_TOKEN"}
```

Attach that secret to the guard's function and to nothing else:

```python
@app.function(secrets=[modal.Secret.from_name("interpolant-client-token"),
                       modal.Secret.from_name("interpolant-host-key"),
                       modal.Secret.from_name("interpolant-approver-token"),
                       modal.Secret.from_name("provider-credentials")])
@modal.web_server(8080)
def guard(): ...
```

**Reach it, and do not publish it.** It speaks plain HTTP, so the approver
token would cross the internet in a header if you exposed the port. Two ways
that do not:

* keep `listen` on `127.0.0.1` and reach it through `modal shell`, which puts
  you inside the container:
  `modal shell <app>::guard` then `curl -u a:$INTERPOLANT_APPROVER_TOKEN http://127.0.0.1:8781/api/pending`;
* or bind it to `0.0.0.0:8781` and put a second `@modal.web_server(8781)`
  **behind Modal's own proxy auth** in front of it, so Modal authenticates
  the person before the approver token is ever presented. Do not expose it
  with no proxy auth: `interpolant doctor` warns when `listen` is not
  loopback, and that warning is this paragraph.

Either way the agent's Sandbox cannot reach it: its `outbound_policy` allows
the guard's agent port and nothing else, and it has no approver token to
present if it could.

`interpolant doctor` reports a guard with **no** approvals block as a
warning, because in a container that silence means a held action waits for
ever.

---

## 4. Credentials

The guard holds every credential; agents never receive them. On Modal:

* provider tokens and the host key come from **`modal.Secret`**, never from
  the image and never from the repository;
* **a proxied MCP server's own credential is named, not written.** In
  `guard.json`, write `"GITHUB_PERSONAL_ACCESS_TOKEN": "$env:GITHUB_TOKEN"`
  or `"$file:/run/secrets/token"` — the guard reads it at start-up from the
  Secret attached to the guard's container. `guard.json` travels in the image;
  a credential written in it is in the image, and `interpolant doctor` calls
  that `BAD`. See
  [§9a](CUSTOMER_INTERFACE.md#9a-run-an-mcp-server-behind-the-guard-stdio);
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
