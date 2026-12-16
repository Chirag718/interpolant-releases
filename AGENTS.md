# Interpolant, for a coding agent setting it up

You are reading this because someone asked you to put their AI agent behind
Interpolant. This file is written for you: it is the whole setup, in order,
with the exact commands. Nothing here is aspirational — every command and
every config key below exists in the shipped binary. If something you expect
is missing, it is missing on purpose; check `interpolant --help` rather than
guessing a flag.

Humans: `START_HERE.md` is the same material written for a person.

---

## 1. What this is, in four sentences

Interpolant is a **guard** that sits between an AI agent and the systems it
calls. Every call becomes a named **action** (`invoice.read`,
`file.write`), and a policy decides it before anything is sent. The guard
holds the credentials, so the agent never has them — an agent that is
jailbroken still cannot authenticate to anything. Every decision, allowed or
refused, is appended to a hash-chained log.

What that buys the person who asked you: a write their agent should not have
made does not happen, and they can show an auditor what happened instead of
promising it.

---

## 2. Install

One line, per platform. Both carry compiled binaries; no toolchain needed.

```bash
# Linux x86_64 (this is what Modal images are)
pip install https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-manylinux_2_28_x86_64.whl

# macOS arm64
pip install https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-macosx_11_0_arm64.whl
```

Check it: `interpolant --version`.

---

## 3. Set the project up

Run this **in the agent's project directory**.

```bash
interpolant init          # the agent has MCP servers
interpolant init --direct # the agent calls HTTP APIs through the SDK instead
```

`init` backs up every file it touches before changing anything, and
`interpolant undo` restores them. It writes `.interpolant/`:

| Path | What it is |
| --- | --- |
| `.interpolant/guard.json` | the config every other command reads |
| `.interpolant/policies/` | schema, ceiling, workflow policy, scope file, declarations |
| `.interpolant/decisions.jsonl` | the hash-chained log |
| `.interpolant/host.key` | the key that signs task tokens |

**Two things in `init`'s output you must not skip.**

1. **It renames every MCP tool to `<server>__<tool>`.** The guard proxies all
   servers under one name, so the prefix is unavoidable. If the agent's code
   matches tools by name, update it to match on the `__` suffix. This breaks
   agents silently otherwise — the tool is simply not found.
2. **It starts in `"mode": "shadow"`** — observe. Everything is recorded,
   **nothing is blocked**. That is deliberate. Do not switch to `enforce`
   until the log has been read.

### Each server's environment is yours to supply

`init` copies the agent's MCP server entries into `guard.json` **verbatim**.
From then on the guard starts each server, so the server gets the guard's own
environment plus exactly what its `env` block names — and **not** the
environment of whatever started it before.

Check every entry under `"servers"` before the first run:

* A value like `${env:GITHUB_TOKEN}` or `${input:token}` was expanded by the
  MCP client, not by the guard. The guard refuses to start on one.
* A server that relied on a variable being exported in somebody's shell needs
  that variable named in `env`, because in a container nothing exports it.
* **Never write a credential in `guard.json`.** It is a file in the project,
  and you can read the project's files, which means so can anything else
  running as you. Write **where the value comes from** instead:

  | Write | Reads from |
  | --- | --- |
  | `"$env:GITHUB_TOKEN"` | the guard's own environment — a platform secret (`modal.Secret`, a Kubernetes secret) |
  | `"$file:/run/secrets/token"` | a file, which must be readable by its owner alone |
  | `"$keychain:github"` | the OS keychain (`security` on macOS, `secret-tool` elsewhere) |
  | `"$plain:value"` | the value itself, when it is not a credential but is named like one |

  `interpolant doctor` reports a credential written in plain text as **BAD**,
  by name. If you are moving one, put it in the platform's secret store or an
  owner-only file and leave only the `$env:`/`$file:` line behind — do not
  paste it into any file in the repository, and do not print it.

Get this wrong and nothing looks wrong: the server starts, the handshake
works, the guard prints `ENFORCING`, and every call fails inside the server as
that API's own error, with nothing in the decision log to explain it.
`interpolant doctor` starts each configured server and shakes hands with it,
so run it and read those lines.

---

## 4. Run the agent under a task

A guard decides for exactly one task at a time, and the task's **scope** is
what stops a correctly-permitted action from touching the wrong record.

```bash
interpolant run \
  --scope account_id=C-77 \
  --user alice@acme.com \
  --role analyst \
  -- python your_agent.py
```

- `--scope key=value` binds one scope key. Repeat it for more.
  **A key nobody names is a key nothing is in scope for** — that is the safe
  direction, and it means a bare `run` with no scope permits nothing rather
  than everything.
- `--user` / `--role` go in the host-signed token, so the agent cannot
  change them. Without them the task has no roles and any policy rule
  conditioned on a role cannot fire.
- `--require-approval <action>` holds one more action for a person's
  sign-off. It can only **add**: a task cannot drop an approval the policy
  asks for.

From Python, the same thing:

```python
import interpolant

with interpolant.task(account_id="C-77", user="alice@acme.com",
                      roles=["analyst"]):
    client = interpolant.wrap(your_api_client)   # points it at the guard
    ...
```

`interpolant.wrap` swaps the client's base URL. Where it cannot find one it
**says so** rather than returning a client that quietly still calls the real
API. A denied call raises `interpolant.Denied`.

---

## 5. Read what happened, then enforce

```bash
interpolant report           # the run you just made
interpolant report --each    # one line per decision: action, verdict, why
interpolant report --all     # the whole log
```

`report` defaults to the **latest run**. The log is append-only, so reading
all of it reports a previous integration's decisions as if they were this
one's.

Then, and only then, set `"mode": "enforce"` in `.interpolant/guard.json`
and restart the guard. The order is the product: observe until the log stops
surprising you, then turn it on.

Independent check, which needs no keys, credentials or policies — which is
what makes it something an auditor can run:

```bash
interpolant-logcheck .interpolant/decisions.jsonl
interpolant-dashboard .interpolant/decisions.jsonl -o report.html
```

---

## 6. Add the customer's own systems — configuration, not code

This is the part most setups need, and **none of it requires writing Rust**.
Everything goes in `.interpolant/policies/declared-actions.json`.

Pick by direction. Getting this wrong costs an afternoon:

| The agent calls… | Direction | Block to use |
| --- | --- | --- |
| an HTTP API of theirs | the guard forwards it | `actions` + `routes` |
| **its own MCP server, over stdio** | through the guard's proxy | `tools` |
| a hosted MCP server, e.g. Salesforce's | the guard calls out | `mcp` |

### 6a. An HTTP API

```json
{
  "scope_keys": ["st_tenant", "job_id"],
  "actions": {
    "servicetitan.job.read": {
      "system": "servicetitan",
      "keys": ["st_tenant", "job_id"],
      "group": "read"
    }
  },
  "routes": {
    "servicetitan": [
      { "method": "GET",
        "match": "/jpm/v2/tenant/{st_tenant}/jobs/{job_id}",
        "action": "servicetitan.job.read" }
    ]
  }
}
```

A `{hole}` in `match` becomes a **scope key**: a task scoped to one tenant
cannot read another tenant's jobs, and nobody added a `st_tenant` field to
the guard to get that.

### 6b. The agent's own stdio MCP server — the common case

Before this existed, a stdio MCP server with no mapping compiled into the
guard was **observe-only**: every call logged, no policy asked about any of
them. Now:

```json
"tools": {
  "northwind-books": [
    { "tool": "lookup_po",
      "action": "northwind.po.lookup",
      "method": "GET",
      "target": "/northwind/clients/{clientId}/purchase-orders/{poNumber}" },
    { "tool": "file_document",
      "action": "northwind.document.file",
      "method": "POST",
      "target": "/northwind/clients/{clientId}/filed",
      "body": ["documentId", "note"] }
  ]
}
```

- Keyed by the **server name in `guard.json`**; `tool` is the name the
  server itself lists, *before* the `__` prefix.
- `{clientId}` is filled from the **tool argument** of that name.
- `body` lists tool arguments copied into the request body. Everything else
  the agent sent is dropped. A `GET` may not use `body`.

**Why there is a path here when a stdio tool has no URL:** the route table is
the one thing that turns a request into an action and its scope attributes.
A mapping that went straight from tool arguments to scope keys would be a
second place a scope key could come from, and two such places disagree
eventually. For a stdio server **nothing is ever sent to that target** — it
is the name the policy and the route table know the action by. So a declared
tool also needs a `routes` entry for its action.

### 6c. A hosted MCP server the guard calls

```json
"mcp": {
  "salesforce": {
    "host": "api.salesforce.com",
    "endpoint": "/platform/mcp/v1/platform/sobject-reads",
    "tools": [
      { "action": "salesforce.schema.read",
        "tool": "getObjectSchema",
        "arguments": { "objectApiName": "{sf_object}" } }
    ]
  }
}
```

`guard/policies/examples/salesforce/` is a working example.

### A mapping is an allowlist

A tool with no entry **cannot be called** — not "is called unpoliced". A
server that grows a `delete_everything` tool next week grows it out of reach.
This is intended; do not "fix" it by adding a catch-all.

### What start-up refuses, so you find out now and not in production

The guard will not start if a mapping does not mean what it claims:

- a tool's `target` **routes to a different action** than the mapping says.
  This is the one worth the check: everything still works and the policy is
  about something else.
- a `target` routes nowhere.
- a `{hole}` names nothing that could be an argument, or appears twice.
- an argument is both a hole and a `body` field.
- `body` on a `GET`.
- an empty tool list on a server (it would refuse that whole server).

---

## 7. Turning a declared action on

A declared action is **denied until the ceiling names it** — a ceiling works
by `forbid`, and a brand-new action is one no ceiling has an opinion about.
So adding an action is safe by default.

```bash
# 1. Edit the declarations file (section 6).
$EDITOR .interpolant/policies/declared-actions.json

# 2. Approve that edit. `init` pinned the file by digest; this re-pins it,
#    printing the old digest, the new one, and what the file now declares.
#    It refuses to pin a file that does not parse.
interpolant acknowledge servicetitan.job.read --repin-actions

# 3. See what the guard thinks of the project. This runs the guard's own
#    start-up validation, including resolving every tool target in `tools`
#    against the routes the bundle declares -- so a bundle `doctor` passes
#    is a bundle the guard starts on. Fix anything it marks BAD before you
#    start a client: a guard that exits at start-up looks, to an MCP client,
#    exactly like a connection that closed.
interpolant doctor

# 4. Lift the ceiling. It prints the exact Cedar it would append and writes
#    nothing until you name the action a second time.
interpolant acknowledge servicetitan.job.read
interpolant acknowledge servicetitan.job.read --yes servicetitan.job.read

# 5. Permit it in the workflow policy. The ceiling only stops bounding it;
#    your policy is what grants it.
$EDITOR .interpolant/policies/starter.cedar

# 6. Run, with the task's scope binding every key the action carries.
interpolant run --scope st_tenant=42 --scope job_id=7 -- python agent.py
```

`acknowledge` reads the project's own `guard.json` for its policy directory
and tenant, so inside a project you ran `init` in you pass neither
`--policies` nor `--tenant`.

---

## 8. Credentials — the rule you must not break

**The guard holds every credential. The agent never receives one.** Do not
put an API key, a client secret or a Nango secret key in the agent's
environment to "make it work". If an agent process can read a credential,
the guard is decoration.

Two supported sources:

```jsonc
// guard.json — a self-hosted Nango, per customer, holding sign-ins for all
// of that customer's own end customers. Never shared across customers.
"nango": {
  "url": "https://nango.acme.internal:3003",
  "connections": {
    "api.salesforce.com": { "integration": "salesforce-mcp", "connection_id": "acme-prod" }
  }
}
```

Or `GUARD_CRED_<SYSTEM>` in the **guard's** environment, read once at
start-up (so sidecar rotation means restarting it).

```bash
interpolant credentials check            # prints a length and a few chars, never a value
interpolant credentials revoke <system>  # deletes the connection in Nango; needs --yes
```

`revoke` does not reach into a guard already running — stop that too.

---

## 9. Deploying on Modal

Read `MODAL.md` before you write any Modal code. The short version, because
getting it wrong looks like it works:

`outbound_policy`, `block_network` and the egress allowlists are
**`modal.Sandbox` parameters**. Modal documents **no egress control on
`@app.function` at all**. So: run **the agent in a restricted Sandbox** whose
policy allows the guard's host and blocks everything else, and run the guard
as an ordinary service. You restrict the part you do not trust.

---

## 10. When a call is denied

Read the reason; they are specific on purpose.

| Reason | What to do |
| --- | --- |
| `out_of_task_scope` + `unbound_scope_keys` | the task did not bind a key the action carries. The message names it and gives the exact `--scope key=<value>` to add; `interpolant report` names it too, under "Denied for want of a binding". |
| `the policy does not permit <action> here` | add a `permit` to the workflow policy. The ceiling is not the problem. |
| `<action> is outside the organisation's ceiling` | `interpolant acknowledge <action>`. |
| `<action> is not an action the guard knows` | no route or tool mapping reaches it — section 6. |
| `needs a person's approval` | the guard is holding it. A person approves at the approvals door (`approvals` in `guard.json`, usually `http://127.0.0.1:8781/`), and you call again. **You cannot approve it yourself**: that door takes a credential you are not given, and asking the user for it is asking them to defeat their own guard. Tell them what is waiting and let them answer. |

**Branch on `structuredContent.status`, not on the words.** A failed tool call
through the guard carries one of four:

| `status` | What it means | What to do |
|---|---|---|
| `pending_approval` | held for a person | tell the user where to approve; call again after |
| `denied` | the guard said no | do not retry. Say what was refused and why |
| `tool_error` | **the guard allowed it; the system itself failed** | the message is the system's own, not the guard's. Read it and act on it — it usually says what to do instead. Do not blame the guard, and do not retry unchanged |
| `no_answer` | allowed, no tool result came back | read `may_have_happened`. `true` (timeout, dead server) means **check before retrying or you may do it twice**; `false` (a JSON-RPC protocol error) means nothing ran and a corrected call is safe |

The commonest mistake here is treating `tool_error` as a permission problem
and asking the user to loosen the policy. The policy already allowed it.

**Do not route around a denial.** Calling the API directly to get past the
guard defeats the entire thing, and the log will show you did. If an action
should be allowed, change the policy.

---

## 11. What is not built

State this plainly to whoever asked you; do not imply otherwise.

- **No connector has been run against a real API yet.** Drive, SharePoint,
  Salesforce and ServiceTitan are declared and routed, not proven.
- The dashboard is a **static HTML page**, not live.
- **No spending or usage limits, and no kill switch.**
- Approvals work but can only be answered **at a terminal**, which a cloud
  container does not have.
- A live Nango has never been tested end to end.

`STATUS.md` in the source repo is kept honest about real / mocked / planned.
`CUSTOMER_INTERFACE.md` is the only contract to build against.
