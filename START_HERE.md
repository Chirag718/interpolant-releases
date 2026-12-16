# Interpolant — start here

A permission layer for AI agents. The agent asks; the guard decides, holds
the credentials, and writes down what happened.

Last updated **2026-12-15**. The full contract is
[`CUSTOMER_INTERFACE.md`](CUSTOMER_INTERFACE.md) (long, and the only thing
your code should rely on). This page is the short version: what it does, how
to see it work in fifteen minutes, and what we need from you.

---

## The idea, in four sentences

An agent never holds a credential. It makes an ordinary HTTP call, or an MCP
tool call, to a guard running beside it; the guard decides whether that exact
action is allowed, attaches the credential itself, and forwards it. The
decision is a policy you write plus a company **ceiling** that the policy
cannot exceed — `forbid` always beats `permit` — and the task's own scope,
so a job scoped to one account cannot touch another even when the policy
would allow it. Every decision is appended to a hash-chained log.

What that buys you: **a credential an agent cannot leak, because it never has
it**, and a boundary that is configuration rather than code.

---

## Fifteen minutes to a real decision

Needs Python 3.9 or newer. Nothing else -- no GitHub access, no toolchain.

```bash
# 1. Install. One line for your platform; nothing else is needed.
python3 -m venv .venv && . .venv/bin/activate

# Linux x86-64 -- any current Modal image
pip install https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-manylinux_2_28_x86_64.whl

# ...or macOS arm64
pip install https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-macosx_11_0_arm64.whl

interpolant --version

# 2. Set your project up. This finds your agent's MCP config, copies every
#    file it will change, and points the agent at the guard.
interpolant init                 # --direct if your agent has no MCP servers

# 3. Check the environment before trusting it. This runs the guard's own
#    start-up validation too, so a project `doctor` passes is one the guard
#    starts on.
interpolant doctor

# 4. Run the agent under a task token, scoped to one account.
interpolant run --scope account_id=ACME --user alice@acme.com --role analyst \
    -- python your_agent.py

# 5. Read what it decided. `logcheck` re-walks the hash chain with no access
#    to keys, credentials or policies -- which is what makes it something an
#    auditor can run.
interpolant report            # the run you just made. --all for the whole log
interpolant report --each     # one line per decision: action, verdict, why
interpolant-logcheck .interpolant/decisions.jsonl
interpolant-dashboard .interpolant/decisions.jsonl -o report.html
```

**Two things `init` prints that matter.** If you connect over MCP, it rewrites
your client config so every tool is offered as `<server>__<tool>` — the guard
has to proxy under one name per server — so **an agent that looks its tools
up by name needs the `__` suffix**. And it names the policy directory it
made: `acknowledge`, `report` and the rest read your project's config and use
it, so you do not pass `--policies` on a project you ran `init` in.

**If your agent has MCP servers, check what each one is given.** `init`
copies your client's server entries into `guard.json` *verbatim*, and from
then on the guard starts each server -- so a server gets the guard's own
environment plus exactly what its `env` block names, and nothing from
whatever used to start it. A value like `${env:GITHUB_TOKEN}` was expanded by
your MCP client, not by the guard; the guard refuses to start on one. Get
this wrong in the other direction and nothing looks wrong: the server starts,
the handshake works, the guard prints `ENFORCING`, and every call fails
*inside the server* as that API's own error. `interpolant doctor` starts each
configured server and shakes hands with it, which is what catches this --
[§9a](CUSTOMER_INTERFACE.md).

**When a tool fails, your agent reads the tool's own words.** A failed call
through the guard says which of four things happened in
`structuredContent.status`: `pending_approval` (held for a person), `denied`
(the guard said no), `tool_error` (**the guard allowed it and the system
itself failed** -- the message is the system's, not ours), or `no_answer`
(allowed, no tool result came back -- read `may_have_happened` before you
retry). Branch on that, never on the text.

**If your policy holds anything for a person, give the guard a door they can
answer at.** `init` writes an `approvals` block and a separate approver token;
a person opens `http://127.0.0.1:8781/`, signs in with that token, and sees
every held action with two buttons. It is a second listener with a second
credential on purpose: your agent holds the caller token, and one door would
let it approve its own held actions. Without it, the only approver is whoever
is at the terminal the guard was started from -- and in a container there is
nobody there, so a held action waits for ever.

**And do not write a credential in `guard.json`.** It is a file in your
project. Write where the value comes from instead: `$env:NAME` for a platform
secret, `$file:/path` for a file readable by its owner alone,
`$keychain:SERVICE` on a laptop. `doctor` reports a plain-text credential as
`BAD`, and on the direct path `interpolant run` keeps every `$env:` variable
your servers use out of the agent's own environment.

`init` starts in **observe** mode: everything is recorded, nothing is
blocked. Run your real workload, read the log, then turn enforcement on when
the log stops surprising you. That order is the point —
[§7](CUSTOMER_INTERFACE.md#7-observe-then-enforce).

---

## Your own systems, without writing Rust

Two things answer this, and they are different directions:

| Your agent calls… | Add it with | Where |
| --- | --- | --- |
| an HTTP API of yours | `actions` + `routes` | [§9b](CUSTOMER_INTERFACE.md) |
| **its own MCP server, over stdio** | `tools` | [§9a](CUSTOMER_INTERFACE.md) |
| a hosted MCP server the guard calls out to, like Salesforce's | `mcp` | [§9b](CUSTOMER_INTERFACE.md) |

The middle row is the common one and it is new. Before it, a stdio MCP server
with no built-in mapping was **observe-only** — every call logged, no policy
asked about any of them — and the only fix was porting the agent to HTTP.
Now you name each tool, what it counts as, and which argument identifies the
resource, and the guard refuses at start-up if the mapping does not mean what
it says.

A tool you do not list **cannot be called**. That is the intended behaviour:
a server that grows a tool next week grows it out of reach.

---

## What is built, and what is not

Honest, because you are going to find out either way.

| | |
| --- | --- |
| **Built and usable** | Install and project setup; both ways in (MCP proxy, or direct SDK); task scope and identity; policy and ceiling; observe-then-enforce; credential custody; your own systems as configuration, over HTTP **or MCP**; the decision log and `logcheck`; `doctor`; `undo` |
| **Built, with a caveat** | Approvals work, but can only be answered at a terminal — a cloud container has no `/dev/tty`, so a held action there cannot be answered yet |
| **Not built** | The **live dashboard** (today's is a static page); **spending and usage limits**; a **kill switch** |
| **Never run against a real API** | Every connector. Google Drive is written and waiting on an OAuth client; Salesforce is written and waiting on one `tools/list` call. See below |

That last row is the one to take seriously. The guard's own decision path is
heavily tested; what has never happened is a real credential reaching a real
vendor API through it.

---

## Credentials

Sign-in, token storage and refresh are a **self-hosted
[Nango](https://www.nango.dev)** in *your* environment — not ours, and not
hand-pasted tokens. It covers all four of your systems: Google Drive,
SharePoint, Salesforce, ServiceTitan.

Three properties worth knowing, because they are structural rather than
promised:

- **The guard never asks Nango for the refresh token.** It asks for an access
  token and nothing else, so the refresh token stays in Nango's database and
  never enters the guard's process. Two tests hold that — one on the URL
  built, one on the bytes a stand-in Nango received.
- **No agent ever sees a credential**, including Nango's own secret key.
  `interpolant run` strips them from the environment it hands the agent.
- **One Nango instance for your company**, holding one *connection* per end
  customer. Not one instance each, and never one shared with another
  Interpolant customer — the boundary Nango claims is between connections,
  not between accounts.

Detail, including the four-system table and what to settle before you deploy:
[§8b](CUSTOMER_INTERFACE.md#8b-credentials-from-a-self-hosted-nango).

**Already have a proxy and a credential sidecar?** Then you do not need most
of this — [§8a](CUSTOMER_INTERFACE.md#8a-if-you-already-run-a-proxy-and-a-credential-sidecar)
is written for exactly that case and says where the guard still insists.

---

## Adding your own systems

Your systems are configuration, not code. Declare the actions, say which
scope keys each carries, and map them — to HTTP routes, or to an MCP server's
tools:

```json
"mcp": {
  "salesforce": {
    "host": "api.salesforce.com",
    "endpoint": "/platform/mcp/v1/platform/sobject-reads",
    "tools": [
      { "action": "salesforce.object.schema",
        "tool": "getObjectSchema",
        "arguments": { "sobjectType": "{sf_object}" } }
    ]
  }
}
```

A tool with no entry **cannot be called**, whatever the server advertises,
and every argument is built by the guard from the action it already decided
about — nothing the agent sent can reach one.

Worked examples for ServiceTitan, SharePoint via Graph, and Salesforce ship
in the wheel. [§9b](CUSTOMER_INTERFACE.md#9b-add-your-own-system-declared-actions).

---

## Two things we need from you

1. **A Google OAuth client marked as an AI agent**, and the Drive MCP API
   enabled (`drive.googleapis.com` and `drivemcp.googleapis.com`). Then the
   first real Drive call happens.
   [§9](CUSTOMER_INTERFACE.md#9-real-connectors) has the exact settings; the
   test itself is written and waiting only on credentials.
2. **One `tools/list` call against your Salesforce Developer Edition org.**
   Ask us for the probe script: it runs in two commands and settles two
   things we are currently guessing — the real argument names, and whether
   an `mcp_api` token reaches the read-only server. It comes with the exact
   Salesforce setup, including the two propagation delays that look like
   broken configuration and are not.

---

## Where to go next

| | |
| --- | --- |
| The contract, in full | [`CUSTOMER_INTERFACE.md`](CUSTOMER_INTERFACE.md) |
| Running beside agents on Modal | [`MODAL.md`](MODAL.md) |

Tell us where this is wrong. The fastest way to find a gap in a permission
layer is to point a real agent at it.
