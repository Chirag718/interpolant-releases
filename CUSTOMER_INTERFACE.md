# CUSTOMER_INTERFACE

**The contract.** Everything here is something you may rely on from outside
this repository. Anything not here is internal and will change without
notice — including every path under `guard/`, every Rust crate, every
module name, and the shape of any file this document does not describe.

A separate repository that uses Interpolant must use only what is on this
page. If something you need is missing, that is a gap in the product, not a
reason to reach into the source tree.

Last updated: **2026-12-15**.

> **Status, honestly.** Items are marked **[built]**, **[stand-in]** (it
> works, against something that is not the real system) or **[not built]**.
> Nothing on this page is aspirational: a section that describes something
> unbuilt says so in its first line.
>
> **The short version of what is and is not there.** Built and usable today:
> install, project setup, both ways of connecting an agent, task scope and
> identity, policy, observe-then-enforce, credential custody, your own systems
> as configuration -- over HTTP and over MCP, in both directions (§9a, §9b) --
> the decision log and `logcheck`,
> `doctor`, `undo`. Not built, and named in
> [What is not here yet](#what-is-not-here-yet): **any connector against a
> real API**, **the live dashboard** (today's is a static page), **spending
> and usage limits**, and **a kill switch**. Approvals work but can only be
> answered at a terminal, which a cloud container does not have.
>
> **OAuth changed on 2026-12-15**: sign-in, token storage and refresh are a
> self-hosted [Nango](https://www.nango.dev) in your own environment
> ([§8b](#8b-credentials-from-a-self-hosted-nango)), covering Google Drive,
> SharePoint, Salesforce and ServiceTitan. The guard asks it for an access
> token and never for the refresh token. What is still missing is refresh
> *during* a task; a guard fetches once at start-up.

---

## Contents

1. [Install](#1-install)
2. [Set a project up: `init`](#2-set-a-project-up-init)
3. [What a guard checks before it starts](#3-what-a-guard-checks-before-it-starts)
4. [Connect an agent](#4-connect-an-agent)
5. [Pass the task's context](#5-pass-the-tasks-context)
5a. [Who the agent is acting for](#5a-who-the-agent-is-acting-for)
6. [Write a policy](#6-write-a-policy)
7. [Observe, then enforce](#7-observe-then-enforce)
8. [Credentials](#8-credentials)
8a. [If you already run a proxy and a credential sidecar](#8a-if-you-already-run-a-proxy-and-a-credential-sidecar)
8b. [Credentials from a self-hosted Nango](#8b-credentials-from-a-self-hosted-nango)
9. [Real connectors](#9-real-connectors)
9a. [Run an MCP server behind the guard (stdio)](#9a-run-an-mcp-server-behind-the-guard-stdio) -- including [what a refusal looks like](#what-a-refusal-looks-like-and-how-to-tell-wait-from-no) and [approving without a terminal](#approving-without-a-terminal-the-approvals-door)
9b. [Add your own system: declared actions](#9b-add-your-own-system-declared-actions) -- including [adding an MCP server by configuration](#add-an-mcp-server-the-mcp-block)
10. [Read the log](#10-read-the-log)
11. [Check the setup: `doctor`](#11-check-the-setup-doctor)
12. [Undo](#12-undo)
13. [Exit codes and failure modes](#13-exit-codes-and-failure-modes)
14. [What is not here yet](#what-is-not-here-yet)
15. [Appendix: how it is built and checked](#appendix-how-it-is-built-and-checked)

Running on a platform rather than a laptop: [`MODAL.md`](MODAL.md), for the
guard beside agents on Modal and for restricting what an agent can reach.

---

## 1. Install

**[built]**, from a wheel. **Not published to PyPI yet** —
`pip install interpolant` will 404, and that is expected today. Either
download a built one (below) or build it yourself.

### Download a built wheel

**Released wheels are public, at
[`interpolant-releases`](https://github.com/Chirag718/interpolant-releases).**
No GitHub account, no repository access and no toolchain:

```bash
python3 -m venv .venv && . .venv/bin/activate

# Linux x86-64: manylinux_2_28 -- Debian 10+, Ubuntu 18.10+, RHEL 8+, Modal
pip install https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-manylinux_2_28_x86_64.whl

# macOS arm64: Apple silicon, macOS 11+
pip install https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-macosx_11_0_arm64.whl

interpolant --version          # interpolant 0.2.3
```

There is no wheel for Windows, Linux arm64 or Intel macOS. `pip` reports no
matching distribution rather than falling back to a source build, which is
the honest failure -- CI publishes no sdist for exactly that reason.

The rest of this section is for people **with access to this repository**,
who want a build newer than the last release.


CI builds and **verifies** the Linux x86-64 wheel: it is built inside
`manylinux_2_28` and then installed into a clean `python:3.12-slim` container
-- a different distribution from the one it was built on, which is the only way
the glibc tag gets tested rather than asserted -- where `verify_install.sh`
makes a real decision on a real request against it.

What that run last produced, verified rather than intended:

```
run       49689056317  (commit 4b692d7, 2026-12-16)
platform  manylinux_2_28_x86_64  (the programs import GLIBC_2.28; the tag says so)
built     interpolant-0.2.3-py3-none-manylinux_2_28_x86_64.whl   22.3 MB
install   PASS -- 26 checks, on Debian 12 (glibc 2.41)
```

**Use that run id**, or a later one. The workflow only fires by hand or on a
change to `sdk/python/**`, so the newest run is not always the newest code:
an earlier wheel can be missing a feature this page describes. Two ways to be
sure, both cheap -- check the commit the run was built from,

```bash
gh run view <run-id> --repo Chirag718/interpolant --json headSha -q .headSha
```

or look inside the wheel for the thing you are about to configure, which is
what we do:

```bash
python3 - <<'EOF'
import glob, zipfile
z = zipfile.ZipFile(glob.glob('dist/*.whl')[0])
b = z.read('interpolant/_bin/guard-http')
for probe in [b'provider_config_key', b'declared_mcp_server_has_no_tool']:
    print(probe.decode(), 'present' if probe in b else 'ABSENT')
EOF
```

`provider_config_key` means the wheel can read credentials from Nango (§8b);
`declared_mcp_server_has_no_tool` means it understands the `mcp` block (§9b).

Needs the GitHub CLI, signed in to an account that can read this repository.

**Today, take it from the workflow run.** This is the path that has actually
been exercised:

```bash
# find a green run of the wheels workflow
gh run list --repo Chirag718/interpolant --workflow wheels --limit 5

# the wheel from one, into ./dist
gh run download <run-id> --repo Chirag718/interpolant \
   --name wheel-linux-x86_64 --dir dist

python3 -m venv .venv && . .venv/bin/activate
pip install dist/interpolant-*-manylinux*_x86_64.whl
interpolant --version          # interpolant 0.2.3
```

**Artifacts expire** (90 days by default) and a release asset does not, so once
a version is tagged, prefer the release:

```bash
gh release list --repo Chirag718/interpolant --limit 5
gh release download v0.2.3 --repo Chirag718/interpolant \
   --pattern '*manylinux*_x86_64.whl' --dir dist
```

That second path is **not yet exercised**: no version has been tagged, so the
release job has only ever been skipped. Use the run-artifact commands above
until a tag exists.

macOS arm64 is built on a Mac, not in CI, so it is not a release asset yet;
build it from a checkout as below. On any other platform there is no wheel:
the source distribution installs the Python package alone and you build the
programs with `cargo build --release`.

### Build it yourself

```bash
# in a checkout of this repository
source guard/scripts/env.sh                # puts cargo on PATH
sdk/python/scripts/build_wheels.sh         # -> sdk/python/dist/*.whl
pip install sdk/python/dist/interpolant-0.2.3-py3-none-*.whl
```

That wheel is the whole product: nothing else is fetched and nothing is
compiled at install time. It carries both the programs and the policies —
the schema, the tenant ceilings and the example workflows — built and
packaged together, so the action list compiled into the programs and the
schema they read cannot disagree. The build fails rather than shipping a
pair that does.

Print where they landed:

```bash
interpolant policies      # .../site-packages/interpolant/_policies
```

Use that for `policies_dir` in a guard config. (A checkout has no packaged
copy; use its `guard/policies/` directory.) Check it with
`sdk/python/scripts/smoke_install.sh`, which installs it into a throwaway
virtual environment and runs it.

Build the wheel on the platform you will install it on, or pass
`--plat-name` (see [Platforms](#platforms)): a wheel carries native
programs, so one built on macOS will not run on Linux.

Publishing is deliberately a separate, manual step. A wheel carrying
compiled programs is something a person signs off on, not something a build
script pushes. When it is published, the first block above becomes
`pip install interpolant` and nothing else here changes.

One package carries both the Python SDK and five compiled programs:

| On `PATH` as | What it is |
|---|---|
| `interpolant` | the command a person runs |
| `interpolant-mcp-guard` | the guard an agent's MCP **client** starts |
| `interpolant-guard-http` | the guard's HTTP front door, which the SDK talks to |
| `interpolant-logcheck` | re-walks a decision log's hash chain, with no access to keys or policies |
| `interpolant-dashboard` | turns decision logs into one self-contained HTML page |

Every name but `interpolant` is prefixed, so installing this package does
not take `dashboard` or `logcheck` out from under whatever else owns those
names on your machine. Inside the package the programs keep their own names
(`mcp-guard`, `logcheck`, ...), which is how `interpolant` finds them
beside itself; you only need the prefixed names to run one by hand.

They are the real programs, not wrappers: an MCP client that starts
`mcp-guard` is talking to the guard itself over the descriptors it opened,
and killing that process kills the guard.

You rarely name any of them yourself. `interpolant init` writes an absolute
path into your agent's MCP config, and `interpolant run` starts the HTTP
door by absolute path — so an installed set stays a set, whatever `PATH`
says.

### Platforms

| | |
|---|---|
| macOS, Apple silicon | wheel, `py3-none-macosx_11_0_arm64` |
| Linux, x86-64 | wheel, `py3-none-manylinux_2_28_x86_64` |
| anything else | the source distribution installs the **Python package only**; build the programs with `cargo build --release` and put them on `PATH` |

One wheel per platform, not per Python version: the programs are ordinary
executables, so any Python 3.9 or later will do.

The Linux tag is **computed from the binaries, not from the build machine**.
`build_wheels.sh` reads the highest `GLIBC_2.x` symbol the programs import and
names the wheel after that. A tag claiming an older glibc than the programs
need is worse than no wheel at all: pip installs it, and then every program
dies at exec with a message about a missing symbol rather than about the
wheel. The shipped Linux wheel is built inside `manylinux_2_28`, which covers
Debian 10+, Ubuntu 18.10+ and RHEL 8+ — including the Debian images Modal
runs. `interpolant doctor` is the check after installing; the whole install
can be checked with `sdk/python/scripts/verify_install.sh`, which uses nothing
but the installed wheel.

### What you must install yourself

**Nothing.** The wheel is the whole product. A guard validates its policy
against the Cedar schema and starts, in milliseconds, with nothing on
`PATH` — not even `PATH` itself.

One optional command, [`interpolant verify`](#3-what-a-guard-checks-before-it-starts),
needs **cvc5**. **You run it yourself, when you choose to**; a guard never
runs it and never looks for a solver. It proves that a workflow policy
cannot exceed the organisation's ceiling for *any* request — a stronger
statement than the per-request check, which the guard makes on every
decision either way. Install cvc5 from your package manager or from
[cvc5.github.io](https://cvc5.github.io) if you want that check; the version
this project pins is in `docs/VERSIONS.md`.

`interpolant --version` reports the same number as `pip show interpolant`;
the build refuses to produce a wheel where the two differ.

### Pointing at a build

For development against a checkout, set any of these to an absolute path and
it wins over both the bundled copy and `PATH`:

```
INTERPOLANT_BIN        the `interpolant` command
INTERPOLANT_MCP_GUARD  mcp-guard
INTERPOLANT_GUARD_HTTP guard-http
INTERPOLANT_LOGCHECK   logcheck
INTERPOLANT_DASHBOARD  dashboard
INTERPOLANT_GUARD      the guard binary `interpolant init` writes into an
                       agent's MCP config
```

---

## 2. Set a project up: `init`

**[built]**

Run this in the repository that holds your agent.

```bash
interpolant init                      # an agent with MCP servers
interpolant init --direct             # an agent that calls APIs through the SDK
interpolant init --agent-config <path>
interpolant init --force              # go on despite uncommitted changes
interpolant init --verify             # also run the optional check (needs cvc5)
```

What it does, in this order, and never out of order:

1. finds your agent's MCP configuration (`.mcp.json`, `mcp.json`, Claude
   Desktop's config, `~/.cursor/mcp.json`) — skipped with `--direct`;
2. **refuses if the repository has uncommitted changes**, unless `--force`;
3. **copies every file it is about to change, before changing it**, and tags
   the repository;
4. generates a host key, readable only by its owner;
5. writes `.interpolant/`;
6. rewrites the agent's config so its servers are reached through the guard.

`init` does not look for a solver and does not need one. It writes
`"solver": null` into `guard.json`, which is a slot for *you* to fill if you
ever want `interpolant verify` to use a particular binary; left null, that
command looks on `PATH` when you run it. With `--verify`, `init` also runs
[`verify`](#3-what-a-guard-checks-before-it-starts) once, and that is the
only path through `init` that touches a solver at all.

It starts in **observe mode**: every call is recorded and nothing is
blocked.

### What `.interpolant/` holds

This directory and the names in it are part of the contract.

| Path | |
|---|---|
| `guard.json` | the guard's configuration (below) |
| `host.key` | 32 random bytes, hex, mode `0600`. Signs task tokens, approvals and the attestation |
| `client.token` | 32 random bytes, hex, mode `0600`. The caller token a guard off loopback requires. Unused on loopback, and generated anyway so that nobody has to invent a secret at deployment time. **Give this to an agent's container; never the host key** — anything holding the host key can mint a task token for any scope |
| `task.token` | this job's signed token. `interpolant run` and `interpolant token` write it |
| `policy.attestation` | empty until you run the optional `interpolant verify`, which writes its signed answer here |
| `policies/` | `schema.cedarschema`, `open-ceiling.cedar`, `starter.cedar`, `starter.scope.json`, `tenants.json` |
| `decisions.jsonl` | the decision log, one hash-chained JSON line per decision |
| `approvals.ledger` | ids of approvals already used, one per line |
| `backups/` | what `init` copied, and the manifest `undo` reads |

`decisions.jsonl` and `approvals.ledger` must stay two separate files, and
the guard refuses to start if they are the same file.

### `guard.json`

Read by `mcp-guard` and `guard-http`. Unknown keys are **refused**, so a
typo is an error rather than a setting that does nothing.

```json
{
  "policies_dir": "/abs/path/.interpolant/policies",
  "tenant": "you",
  "scope": "starter.scope.json",
  "attestation": "/abs/path/.interpolant/policy.attestation",
  "task_token_file": "/abs/path/.interpolant/task.token",
  "host_key_file": "/abs/path/.interpolant/host.key",
  "solver": "/abs/path/to/cvc5",
  "log": "/abs/path/.interpolant/decisions.jsonl",
  "ledger": "/abs/path/.interpolant/approvals.ledger",
  "mode": "shadow",
  "upstreams": {},
  "servers": {},
  "approvals": {"listen": "127.0.0.1:8781", "token": "$file:/abs/path/.interpolant/approver.token"}
}
```

| Key | |
|---|---|
| `policies_dir` | where the schema, ceiling, policy and scope files are |
| `tenant` | which entry of `tenants.json` supplies the ceiling and the pinned digests |
| `scope` | the scope file, relative to `policies_dir` |
| `attestation` | where `interpolant verify` keeps its answer. Read only when `require_attestation` is true. Relative paths are relative to **`guard.json`**, not to the working directory, because a client starts the guard from wherever it happens to be. Default: `policy.attestation` beside `guard.json` |
| `require_attestation` | **off by default.** On, the guard will not start until `interpolant verify` has passed, and stops starting the moment any policy file changes. That is the point of it, and also why it is not the default |
| `task_token_file` | where the guard reads this job's token |
| `host_key_file` | the signing key. Preferred over the environment |
| `solver` | **`null`, and that is the normal value.** A path here is used only by `interpolant verify`, when *you* run it. **A guard never runs a solver and never looks for one**; `init` does not search for one either. Set it only to point that one command at a particular cvc5 binary instead of whatever is on `PATH` |
| `log`, `ledger` | the two files above |
| `mode` | `"shadow"` (observe) or `"enforce"`. **Required**, and nothing else is accepted: this is the field that decides whether the guard blocks anything, so a spelling it does not recognise is a refusal rather than a default |
| `upstreams` | `{"<system>": "<addr>"}`. `"tls"`, `"tls:<port>"`, or `host:port` for a mock on loopback only. See [Credentials](#8-credentials) |

**If you write your own stand-in for a system,** it must answer HTTP/1.1 with
a `Content-Length`. The guard sends `Connection: close` and reads a framed
reply, so a stand-in built on Python's `BaseHTTPRequestHandler` without
`protocol_version = "HTTP/1.1"` answers HTTP/1.0 with no length, and the guard
reports `upstream_unavailable` — which looks like a fault in the guard and is
not one. `verify_install.sh` has a three-line example that does it correctly.
| `servers` | the MCP servers the guard proxies, in the shape `mcp.json` uses |
| `listen` | where `guard-http` listens, as `host:port`. Default `127.0.0.1:0` — an ephemeral loopback port, which is what a guard started beside its agent has always used. Set it to serve agents in **another container**. Off loopback the guard **requires** a caller token and refuses to start without one; see below |
| `client_token_file` | the caller token, written by `init`. Default: `client.token` beside `guard.json`. `GUARD_CLIENT_TOKEN` wins when both are set, because that is how a Modal Secret or a CI runner supplies it |
| `approvals` | the door a person answers a held action at: `{"listen": "host:port", "token": "<source>"}`, both required. A **second** listener with a **second** credential, because the agent holds the caller token — see [§9a](#approving-without-a-terminal-the-approvals-door). Leave it out and a held action can only be answered at a terminal, which a container does not have. The token is written the way every credential is: `$env:`, `$file:`, `$keychain:` |

### Listening off loopback

A guard beside its agent needs no caller check: anything that can reach
`127.0.0.1` is already the user who started it.

A guard in **another container** is different in kind. It holds the
credentials, so anything that can route to it could perform every action the
task allows. So when `listen` is not a loopback address the guard requires a
caller token and **refuses to start without one**:

**You do not invent this value.** `interpolant init` generates one into
`.interpolant/client.token` — 32 bytes, owner-only, beside the host key — and
names it in `guard.json`. A guard with `listen` set finds it there and starts.
To hand it to an agent in another container, copy that file into your
platform's secret store; [`MODAL.md` §3a](MODAL.md) has the two commands.

`GUARD_CLIENT_TOKEN` overrides the file when set, which is how a Modal Secret
or a CI runner supplies it. `interpolant doctor` says which of the two is in
use, and refuses when `listen` is off loopback and neither is.

Every request must carry it:

```
Authorization: Bearer <GUARD_CLIENT_TOKEN>
```

Anything else is **401**, before any policy is asked, and **nothing is written
to the decision log** for it — the log records what your agent asked this
guard to do, and a caller that cannot authenticate is not your agent.

Two things this token is not. It is **not a provider credential**: it grants
only the right to ask, and the guard still decides every request against the
policy exactly as before, so an agent holding it can do no more than its task
allows. And it is **not a substitute for closing the network** — it says the
caller is your agent, not that nothing else can reach the address. Restrict
inbound access as well; [`MODAL.md`](MODAL.md) shows how.

A name that does not resolve, or resolves to more than loopback, counts as
exposed. When the guard cannot tell, it asks for the token.

You may edit this file. Run `interpolant doctor` afterwards.

---

## 3. What a guard checks before it starts

**[built]**

A guard validates its policy against the Cedar schema and starts. In
milliseconds, with nothing installed. That means:

- every text in the bundle is plain ASCII;
- the schema, the ceiling, the workflow policy and the scope file parse;
- the scope file names only actions and keys the schema has;
- both policy sets validate against the schema **strictly** — and a Cedar
  *warning* stops the load like an error, because a rule Cedar can see never
  applies reads as a rule and does nothing;
- every file matches its pinned digest.

Any of those failing is a guard that does not start, naming what is wrong.

**The ceiling is enforced at every decision.** It is a policy set of its own,
asked on every request, where a `forbid` beats any `permit`. A workflow that
asks for more than the ceiling allows is refused action by action.

### `verify`: checking it up front instead — optional

```bash
interpolant verify                    # check it, and keep the answer
interpolant verify --solver <path>    # when cvc5 is not on PATH
interpolant verify --json
interpolant verify --show             # decode what is there; run no solver
```

`verify` checks that your workflow policy **cannot permit what your
organisation's ceiling forbids** — for every request type at once, rather
than one request at a time — and that the policy is not vacuous (it permits
*something*). It answers that with a solver, which is why it needs cvc5. It
writes `policy.attestation`: the answer, with the SHA-256 of every byte that
affects a decision, signed with your project's host key.

Nothing requires this. It is the difference between being told at start-up
that a workflow cannot cross the line and finding out at the first request
that does.

### Making it required: `require_attestation`

Set `"require_attestation": true` in `guard.json` and the guard will not
start until `verify` has passed, verifying the answer against the exact
bytes being loaded — a MAC and a SHA-256, no solver. Then change a policy, a
ceiling, a schema or a scope file and **the guard will refuse to start**
until you run `verify` again; it will name the file that changed. That is
the point of the setting, and also why it is off by default.

### What it does not protect against

The MAC uses your host key, which lives in the same owner-only directory as
the policies. Anyone who could forge an attestation could have edited the
ceiling instead. What the MAC catches is a stale, truncated, hand-edited or
copied-from-another-project file, and it makes the guard's refusal name the
cause. **Detection, not prevention.** Prevention across a fleet is the
signed policy bundle (your organisation's public key at a root-owned path),
which is **[not built]**.

There is no expiry. An attestation is about bytes, and those bytes have not
changed; a deadline would make a guard stop one morning for a reason nobody
could act on. `checked_at` is recorded and `verify --show` prints it.

### If the check fails

Nothing is written. The exit is non-zero and the output names the actions
that exceed the ceiling and a **counterexample** — a concrete request the
workflow permits and the ceiling denies, replayed through Cedar's ordinary
authorizer to confirm it. A failed check can never be the thing that lets a
guard start.

---

### An action your workflow does not bind is refused

A scope file binds each action that carries an account or a path to the
task's own value for it. **An action it does not bind is refused**, with
this in the log:

```
denied: this workflow does not bind this action to the task, so nothing narrows it
```

**Which key.** An action carries one or more scope keys, and usually only one
of them is the one nobody bound -- so that sentence alone sent a reader to
re-read the whole action. The decision line now carries the keys as well, in
`unbound_scope_keys`, and all three places you might be looking name them:

```
$ interpolant report --each
  #    action                        verdict        why
  1    invoice.read account_id=…     deny_scope     denied: this workflow does not bind this
                                                    action to the task…; unbound: account_id, path

$ interpolant report
  Denied for want of a binding
    account_id        invoice.read
    path              invoice.read
```

and the refusal your agent is given says it too, with the flag:

```
invoice.read is outside this task's scope: this workflow does not bind "account_id" and
"path" to the task, so nothing narrows it. Add those keys to the workflow's scope file,
and pass --scope account_id=<value> --scope path=<value> to `interpolant run`.
```

The keys are safe to print because they come from the action vocabulary and
your declarations file, both read at start-up -- never from the request. (That
is also why the log's `note` stays a fixed string: see §13.)

This used to be a start-up failure instead: the guard would not run until
every action the schema named was bound, so adding an action to the
vocabulary broke every scope file already written — a guard that worked
yesterday would not start today, over an action that workflow never uses.

The deny is not cosmetic. The decision step does not narrow an action no
binding names: its scope check is "every binding that names this action is
satisfied", which is vacuously true when none does. So an unbound action
would otherwise be an **unscoped** one. The guard refuses it instead, which
makes adding an action safe by default.

`scopefix --check` still reports unbound actions, because a workflow that
silently refuses an action it was meant to allow is worth knowing about. It
is no longer fatal.

## 4. Connect an agent

**[built]**, both ways. Same decision behind both.

### a. Through MCP

`init` rewrites your agent's config so its servers are replaced by **one**
entry pointing at `mcp-guard`. The servers themselves move into
`guard.json`. Your agent then sees one server, and each tool is named
`<server>__<tool>` — which is also how the log names it.

The client starts the guard. Nothing else is needed, and nothing else is
run.

Limits today:
* **stdio servers only.** A server configured as HTTP is refused when it is
  opened, and named, rather than being treated as something else.
  Streamable HTTP is **[not built]**.
* **A proxied result is passed back unscrubbed.** Harmless while the guard
  holds no credential for an MCP server; it is a real gap the day it does.
* **Credential custody does not hold on this path.** The client starts the
  guard, so the guard is the agent's *child* and inherits its environment by
  construction. `interpolant run` warns instead of stripping. Where custody
  has to hold, use the direct path.

### b. Directly, through the SDK

For an agent that calls APIs in its own code. Add the APIs to `upstreams` in
`guard.json`, then:

```bash
interpolant run -- python agent.py
```

`run` mints this job's token, starts `guard-http`, waits for the address it
prints as the first line of its stdout, and passes it to your agent in
`INTERPOLANT_URL`. In your agent:

```python
import interpolant

with interpolant.task(path="/jobs/J-1042"):
    client = interpolant.wrap(client)     # its base URL now points at the guard
    data = client.get("/drive/files/jobs/J-1042/brief.txt")
```

`wrap()` swaps the client's base URL. Where it cannot find one it **raises**
and tells you to use `interpolant.Client()` — it never hands back a client
that quietly still calls the real API.

```python
c = interpolant.Client()              # when a client's base URL cannot be swapped
c.get("/drive/files/...")             # .get .post .put .patch .delete
```

A refusal raises `interpolant.Denied`, carrying the guard's own reason code
(a fixed string, never text from your request) and status. It is never a
silent empty result.

`interpolant.url()` **raises `NotSetUp`** when `INTERPOLANT_URL` is unset
rather than falling back to the real API — that fall-back would be the one
failure this package exists to prevent.

### The Python API

**[built]**

```python
interpolant.task(**scope)        # context manager; mints this job's token, yields its id
interpolant.wrap(client, base=None)
interpolant.Client(base=None, timeout=30.0)
interpolant.url()                # where the guard is listening
interpolant.report()             # `interpolant report --json`, as a dict
interpolant.verify(solver=None)  # re-check the policy; returns the attestation's claims
interpolant.binary(name="interpolant")   # absolute path to one of the programs
interpolant.Denied, interpolant.NotSetUp
```

---

## 5. Pass the task's context

**[built]**

A policy says what *kind* of thing is allowed. What *this job* is about —
which files, which account, which recipient domains — changes every job, so
it is a **signed task token**, not a policy edit.

```bash
interpolant run   --scope path=/jobs/J-1042 -- python agent.py
interpolant token --scope path=/jobs/J-1042 --scope account_id=ACC-1001
```

```python
with interpolant.task(path="/jobs/J-1042", account_id="ACC-1001"):
    ...
```

`--scope key=value`, repeated once per key, and `--unscoped` are the **only**
arguments these two commands take. Anything else is refused by name, and
nothing is minted:

```
$ interpolant token --account ACME
interpolant: unexpected argument "--account". The arguments are
`--scope key=value`, repeated once per key, and `--unscoped` -- for example:
    --scope account_id=ACME --scope path=/INV-7
```

**A task with no scope is refused.** An empty scope narrows nothing, so it
is never what you want by accident:

```
$ interpolant token
interpolant: no --scope given, so nothing would be in this task's scope.

If this job is about particular things, name them:
    --scope account_id=ACME --scope path=/INV-7
(the keys are the ones your scope file binds; `interpolant doctor` lists them)

If this workflow really does bind no keys, say so:
    --unscoped
Then every action your workflow binds is outside this task's scope, and the
guard refuses it at the first call.
```

`--unscoped` is for a workflow whose actions genuinely bind no keys. It
mints the token and says so on stderr. Note what it does *not* do: it does
not widen anything. An action your workflow binds to a key is outside an
unscoped task's scope, and the guard refuses it at the first call — so
`--unscoped` is a way of saying "this task narrows nothing", not a way of
saying "let this task do anything".

`run` refuses on the same terms, before it starts your agent.

The keys are the scope keys your scope file binds:

| Key | Bound with | |
|---|---|---|
| `path` | `under`, `equals` or `in_list` | a folder prefix, one exact path, or a list |
| `account_id` | `equals` | one account |
| `recipient_domains` | `in_domain` or `in_list` | domains, or exact addresses |

A list is passed as one value per line, which the SDK does for you:

```python
with interpolant.task(path=["F-1", "F-2", "F-3"]):   # with `rel: "in_list"`
```

Three rules that are load-bearing:

* **A key nobody names is a key nothing is in scope for.** An empty
  `task()` scopes *nothing* in, not everything.
* **A request is held to every value of a scoped key.** A mail with ten
  recipients is ten conditions; adding a recipient can only ever narrow what
  is allowed, never widen it. One out-of-scope recipient refuses the whole
  mail.
* **The agent never sees the token and cannot widen it.** It is written
  where the guard reads it, by the `interpolant` binary. The SDK asks for
  one; it cannot sign one.

Scope should come from **your system of record**, never from something the
requester wrote. Taking an account id out of an email subject line was a
real bug here once.

Tokens expire after one hour. Expiry is judged against the guard's own
clock, never a time an agent could influence.

---

## 5a. Who the agent is acting for

A policy can condition on the person: `context.user.roles.contains("dispatcher")`,
`context.user.id`. Identity is given by **whoever starts the job**, and travels
inside the host-signed task token, so an agent cannot change it without
breaking the signature.

```bash
interpolant run \
  --scope account_id=ACME \
  --user alice@example.com --role dispatcher --role auditor \
  -- your-agent
```

| | |
| --- | --- |
| `--user <id>` | Becomes `context.user.id`. |
| `--role <role>` | Repeatable. Becomes `context.user.roles`. |

The same two flags exist on `interpolant token`, for minting a task token from
a backend rather than starting the agent yourself.

**Give these from whatever already verified the person** -- your identity
provider, your application's session, your own backend. Never from the agent,
and never from the model's own text.

### A worked example

A rule that only a dispatcher may fire, and the three ways it can go.

```cedar
@id("schedule-needs-a-dispatcher")
permit (principal, action == Custom::Action::"servicetitan.job.schedule", resource)
when { context.user.roles.contains("dispatcher") };
```

```bash
# Allowed: the role is there, and it came from your backend, not the agent.
interpolant run --scope st_tenant=42 --scope job_id=7 \
  --user alice@example.com --role dispatcher -- python agent.py

# Denied: a real person, but not a dispatcher. The rule does not match.
interpolant run --scope st_tenant=42 --scope job_id=7 \
  --user bob@example.com --role viewer -- python agent.py

# Denied, and the trap: no identity at all. roles is empty, so the `permit`
# never fires. `doctor` warns about exactly this (below).
interpolant run --scope st_tenant=42 --scope job_id=7 -- python agent.py
```

The identity travels inside the host-signed task token, so the log line for
the decision carries the id the backend gave and the agent cannot have changed
it.

One thing to know about reading those denials: when a `forbid` fired, the log
line names it. When a `permit` simply did not match -- which is what both
denials above are -- there is no rule to name, and the record says so
(`(no rule permitted it)` in the dashboard, an empty `rules` list in the
JSONL). Cedar denies by default, so "nothing permitted this" is a complete
answer and not a missing one; it is also why the `doctor` warning below
matters, since a `permit` that never fires and a `permit` that is absent look
identical from the log.

### Passing an OIDC token: planned, not built

`--identity-token` is **[not built]** and is **refused, loudly**, rather than
accepted. The flag is registered so that passing one is an error with an
explanation instead of a silently ignored argument.

The reason it is refused rather than accepted-for-now: the guard has no JWT
verification and no JWKS client, and accepting an unverified ID token would be
**strictly worse than having no identity at all** -- it would look like
verified identity in the log and in every policy decision, and be whatever the
caller typed.

**What to do today:** have your backend verify the token -- it almost
certainly already does, to serve the request that starts the job -- and pass
the claims you trust as `--user` and `--role`. That is the supported path, it
is not a workaround, and a backend that already authenticated the person is a
better place for signature checking than the guard.

**What it will be:** signature verification against the provider's JWKS, with
issuer and audience pinned in configuration. Note for anyone planning around
it: that makes the guard call your identity provider over the network, which
interacts with locking the guard's egress down (see [`MODAL.md`](MODAL.md)).

### If you pass nothing

The task has `id: "unknown"` and **no roles**. That is the safe end -- a rule
conditioned on a role simply never matches -- but it is also a trap, because a
`permit` that never fires looks exactly like a policy that is working until the
one request it was written for is denied. So `doctor` says it:

```
warn  the workflow policy mentions context.user.roles, and nothing here supplies a role
      -> Pass `--user <id> --role <role>` to `interpolant run` (or `token`) from
         whatever already knows who the person is.
```

Earlier versions took the id from `$USER`. That was removed: `$USER` is the
environment of whatever process ran the command, which on a platform is the
agent's own container, and identity an agent can set is not identity.

---

## 6. Write a policy

**[built]** for writing by hand. Drafting from observed behaviour is
**[not built]**.

Policies are [Cedar](https://www.cedarpolicy.com/) files in
`.interpolant/policies/`, in your own repository, reviewed like code. Two of
them, and the distinction is the point:

| | |
|---|---|
| **The workflow policy** (`starter.cedar`) | what this agent may do. Yours to edit |
| **The ceiling** (`open-ceiling.cedar`) | your organisation's red lines. A workflow policy that *could* permit what the ceiling forbids **does not load** |

Both are consulted on every request and `forbid` beats `permit`. The
ceiling's digest is pinned in `tenants.json`, so a workflow's author cannot
choose what the workflow is checked against.

`init` writes a ceiling that permits everything, so every decision rests on
the workflow policy alone. Replace it with your own and pin its digest in
`tenants.json`. (`interpolant verify` will then prove up front that the
workflow cannot exceed it; the guard enforces it at every decision either
way.)

```cedar
@id("job-files")
permit (
  principal,
  action in [Guard::Action::"file.list", Guard::Action::"file.read", Guard::Action::"file.write"],
  resource
)
when { resource.system == "drive" };

@id("no-sharing")
forbid (principal, action == Guard::Action::"file.share", resource);
```

Every rule needs a unique `@id("...")`, which is how a refusal names the
rule that caused it. Cedar **templates** (`?principal`, `?resource`) are
refused: nothing here links one, so the rule would be read by a person and
ignored by the guard.

### The scope file

`starter.scope.json` says how the task token's values are matched.

```json
{
  "workflow": "starter",
  "policy": "starter.cedar",
  "bindings": [
    { "actions": ["file.read", "file.create", "file.write"], "key": "path", "rel": "under" },
    { "actions": ["email.send"], "key": "recipient_domains", "rel": "in_domain" }
  ],
  "approval_actions": ["endorsement.issue"]
}
```

`rel` is `equals`, `under`, `in_list` or `in_domain`. `under` refuses a
value containing `..`, and a task folder written with a trailing slash
covers nothing beneath it.

**Every action that carries a key must be bound.** This is enforced at load:
a scope file with a gap does not load, so no action that touches an account
or a path can fall outside a task's scope through an omission. `init`
generates a complete scope file, so adding actions to the vocabulary cannot
leave yours behind.

The example above is abridged. A real `starter.scope.json` binds every
action in the vocabulary — `init` writes it, and when a release adds an
action your hand-written scope files will stop loading until they bind it
too. The error names the missing pairs.

### Creating a file is scoped by the folder, not by the file

`file.create` takes the folder as its path and the new file's name in the
body, so the scope check is about **where the file goes**:

```bash
POST /drive/files/jobs/J-1042     {"name": "estimate.txt"}
```

A path naming the new file would be a scope check about something that does
not exist yet, and a task scoped to a folder would then be refused its own
folder. The consequence is deliberate: **a task whose scope is a manifest of
existing files can create nothing at all**, because a manifest names files
that exist and a new one is not among them. Scope such a task to a folder
with `under` if it needs to create.

The name must be one path segment — no `/` — because a name carrying one
would make the request about a different folder than the one the scope was
checked against. Content goes in with `file.write`, which is a separate
action and so a separate permission.

`approval_actions` are the actions that need a person's sign-off. An
approval is bound to **one exact action** — name, host, method, path, body
and attributes — is single-use through a locked ledger, and counts for one
task only. Delivering an approval is **[not built]** as a product surface;
there is no Slack and no UI (M4).

**Few by default:** every shipped example starts with `"approval_actions": []`
except the two that exist to demonstrate it. Approvals are policy, so this list
lives in the workflow's scope file where the rest of the policy does.

### Asking for more sign-off, per task

A single job can hold one more action than its policy requires:

```python
with interpolant.task(account_id="C-77", require_approval=["file.write"]):
    ...
```

```bash
interpolant run --scope account_id=C-77 --require-approval file.write -- your-agent
```

The guard takes the **union** of the policy's list and the task's. A task can
ask for more sign-off, never less — it cannot drop an approval the policy
requires. That is what makes it safe for application code to set at all:
on a platform that code may sit in the same container as the agent, so the only
thing it is allowed to do here is add a refusal. (Same rule as the optional AI
check, below.)

It is carried in the **host-signed task token**, so an agent cannot strip it,
and an action the guard does not know is refused rather than accepted — it
would hold nothing and say nothing.

---

## 7. Observe, then enforce

**[built]**

```json
"mode": "shadow"     // observe: every decision recorded, nothing blocked
"mode": "enforce"    // a denied action is not sent
```

Edit `guard.json` and restart the agent. (`interpolant enforce` as a command
is **[not built]**.)

Those two spellings and no others. A guard whose config omits `mode`, or
spells it `"Enforce"` or `"enforcing"`, **does not start** — it says so and
names the two it accepts. There is deliberately no default: until
2026-12-13 the two programs that read this file assumed different ones, so
one config could mean "block" to an MCP client and "observe" to the SDK.

In observe mode the agent gets exactly what it would have got with no guard
at all. Every line carries `would_block`, which says what an enforcing guard
would have done.

**Blocked and would-have-been-blocked are never added together** — not by
the guard, not by `report`, not by `dashboard`. One is work that was
stopped; the other is work that went through and was disapproved of. A
number that blurred them would tell you a system was working when it was
only watching.

---

## 8. Credentials

**[built]**, as environment variables read by the guard — and, better,
**from a self-hosted Nango**, which does the sign-in, the storage and the
refresh: see [§8b](#8b-credentials-from-a-self-hosted-nango). This section is
the environment-variable path, which is still the fallback and still what the
examples use. `interpolant secrets move` is **[not built]** (M2).

The guard holds every credential. The agent holds none and cannot reach a
system directly.

```json
"upstreams": {
  "drive": "tls",
  "mail":  "tls:443",
  "mock":  "127.0.0.1:9001"
}
```

```bash
GUARD_CRED_drive=...    interpolant run -- python agent.py
```

The variable is `GUARD_CRED_` followed by the system's name with every
character that is not a letter, digit or `_` replaced by `_`. The
credential is sent as `Authorization: Bearer <value>`.

Four rules the guard keeps:

* **The key is the hostname dialled**, because the certificate is checked
  against the host the request renders. With no connector that key is the
  system's own name; with one it is the provider's hostname, which is what
  the connector rewrote the request to. Either way the name dialled, the
  name checked and the name the credential is keyed by are **one value** and
  cannot drift. Certificate verification has no off switch. See section 9.
* **A plaintext upstream is refused unless it is a loopback address.** The
  guard will not be configured into putting a credential on the wire in the
  clear.
* **A credential is attached only on a forward, and only this system's.** A
  refused request carries none.
* **A credential is never written into a log line or a reply.** Both are
  scrubbed, including a credential spelled with JSON escapes.

`interpolant run` removes `GUARD_CRED_*` and `GUARD_HOST_KEY_HEX` from the
agent's environment on the direct path, and tells you which it removed.
`GUARD_HOST_KEY_HEX` matters more than a credential: an agent holding the
signing key could mint a task token for any scope and then pass every check
honestly. **On the MCP path they are not removed** — the client starts the
guard, so the guard is the agent's child and cannot be given a secret the
agent lacks. `run` warns, and that limit is real.

A token *you* put in your own environment (`GITHUB_TOKEN`, say) is not
Interpolant's to remove, and your agent can still read it. `doctor` reports
such names — names only, never values.

---

## 8a. If you already run a proxy and a credential sidecar

**[built, with two limits named below]**. Written for teams whose agents
already go out through an egress proxy and already get their credentials
from a sidecar, because that is the common case and because the guard is
*also* a proxy that *also* holds credentials. Two things that each call
themselves the single way out is a real design question, not a detail.

### The short version

| You have | What changes |
| --- | --- |
| An egress proxy the agent is forced through | Keep it, and point it at the guard. It stops being the thing that decides and becomes the thing that makes sure nobody skips the decider. These are different jobs and both are worth doing |
| A credential sidecar | Keep it, and give the credential to **the guard** instead of to the agent. The sidecar is where the credential comes from; the guard is what attaches it to a request it has just authorised |
| Per-request credential fetch from the sidecar | **Not supported.** The guard reads `GUARD_CRED_*` once at start-up. Rotation means restarting the guard |
| The guard dialling *out* through your proxy | **Not supported.** The guard honours no `HTTPS_PROXY`/`HTTP_PROXY`. See "Putting your proxy downstream" below for what does work |

### Layout: your proxy in front, the guard behind it

This is the layout to use. The agent's egress rules allow exactly one
destination — the guard — and your proxy enforces that. The guard makes the
upstream call itself, over TLS it verifies.

```
agent ──► your egress rules ──► guard ──► real system
          "the only address      "is this request allowed,
           you may reach is       for this task, by this
           the guard"             policy" — and the credential
                                  is attached here
```

Why this way round and not the other: the guard's decision is per typed
action, with the task's scope and your policy, and it is the thing that owns
the credential. An egress proxy sees a TLS connection to a hostname. If your
proxy is outside, it cannot see inside the guard's requests to second-guess
them; if it is inside, it sees the guard's traffic and can confirm the guard
is reaching only hosts you expect. Outside is the useful position.

`interpolant-sandboxcheck` checks exactly this for a Modal config: that the
agent's allowed egress is the guard and nothing else, and that no credential
is in the agent's environment. It is in our own gate against a good and a
bad config.

```bash
interpolant-sandboxcheck --guard 10.0.0.5/32 your-sandbox.json
```

### Putting your proxy downstream, if you must

If your proxy is where TLS is terminated and logged and you cannot move it,
there are exactly two configurations the guard accepts, and the reason is
the same in both: **the certificate is checked against the hostname the
action renders**, which is the system's name, and that check has no off
switch.

| Your proxy | Config | Works? |
| --- | --- | --- |
| On loopback in the same container or pod — a true sidecar | `"upstreams": {"drive": "127.0.0.1:8080"}` | **Yes.** A plaintext upstream is allowed on a loopback address and nowhere else |
| Terminating TLS with a certificate valid for the *system's* hostname | `"upstreams": {"drive": "tls:8443"}` | **Yes**, if the certificate carries that name and chains to a root in the webpki store |
| Reachable at another address in your network, plaintext | — | **No.** The guard refuses to put a credential on the wire in the clear and says so at start-up |
| Reachable over TLS but presenting *its own* hostname | — | **No.** The name dialled, the name checked and the name the credential is keyed by are one value by construction |

### What the sidecar hands over, and when

The guard reads each `GUARD_CRED_<system>` **once, when it starts**, and
prints a line per system that has none. So the sequence in your container is:
sidecar first, guard second, agent third.

```bash
# 1. your sidecar writes the token wherever it writes it
TOKEN="$(your-sidecar fetch drive)"

# 2. the guard starts with it, and only the guard
GUARD_CRED_drive="$TOKEN" interpolant run \
  --scope account_id=ACME \
  -- python agent.py          # 3. the agent, with GUARD_CRED_* stripped
```

`interpolant run` removes `GUARD_CRED_*` and `GUARD_HOST_KEY_HEX` from the
agent's environment and tells you which it removed (§8). If your sidecar
also injects the credential into the agent's environment under a name of its
own, **that name is not ours to remove** and your agent can still read it —
`doctor` reports such names, names only. The point of this layout is lost if
the sidecar keeps feeding the agent directly; have it feed the guard.

**A token that expires is an upstream failure, not a refresh.** There is no
OAuth flow (M2, §"What is not here yet"). Today the guard holds what you
gave it until it restarts, and a 401 from the provider is reported as a 401.
If your sidecar rotates on a short clock, restart the guard on the same
clock; `interpolant run` is one process and starting a new one is cheap.

### Where the guard still insists

Three things do not bend to an existing setup, listed so you can design
around them rather than discover them:

* **Off loopback, the guard requires a caller token**, and refuses to start
  without one — it would otherwise be an open proxy for its own credentials.
  You do not invent the value: `interpolant init` generates it into
  `.interpolant/client.token` and `GUARD_CLIENT_TOKEN` overrides the file,
  which is how a platform secret supplies it. Your agents must send it as
  `Authorization: Bearer`. See §2, "Listening off loopback".
* **A guard is bound to one task.** The task token in its config is one
  job's scope. Many agents means many tasks means a token per task, not one
  long-lived guard with a wide scope.
* **MCP servers are stdio only.** If your agents reach MCP servers over
  streamable HTTP today, that path is unbuilt and a server configured as
  HTTP is refused when it is opened rather than treated as something else.

---

## 8b. Credentials from a self-hosted Nango

**[built]**, and it replaces hand-supplied tokens. `GUARD_CRED_*` still
works and is still the fallback; a system named in the `nango` block does not
need one.

What this fixes: `GUARD_CRED_*` means somebody obtains an access token by
hand, pastes it into an environment variable, and pastes a new one when it
expires. No sign-in flow, no refresh, no separation per customer beyond
whoever is pasting being careful. [Nango](https://www.nango.dev) does all
three, for every provider in its catalogue, and **it runs in your own
environment** — the guard asks it for a token, so no credential of yours is
ever held by us.

### What it looks like

```json
"upstreams": {
  "drivemcp.googleapis.com": "tls",
  "graph.microsoft.com":     "tls",
  "api.salesforce.com":      "tls",
  "api.servicetitan.io":     "tls"
},
"nango": {
  "url": "https://nango.acme.internal:3003",
  "connections": {
    "drivemcp.googleapis.com": { "integration": "google-drive",                "connection_id": "acme-prod" },
    "graph.microsoft.com":     { "integration": "sharepoint-online-oauth2-cc", "connection_id": "acme-prod" },
    "api.salesforce.com":      { "integration": "salesforce-mcp",              "connection_id": "acme-prod" },
    "api.servicetitan.io":     { "integration": "servicetitan",                "connection_id": "acme-prod" }
  }
}
```

```bash
NANGO_SECRET_KEY=... interpolant run --scope account_id=ACME -- python agent.py
```

| Key | |
| --- | --- |
| `url` | Where your Nango is. **Plaintext is refused off loopback** — the secret key authorises every credential the instance holds, so it is never sent in the clear. `http://127.0.0.1:3003` is fine for Nango beside the guard |
| `connections.<host>` | Keyed by **the hostname the guard dials**, the same key as `upstreams` and `GUARD_CRED_*`. A connection for a host that is not an upstream is refused at start-up: it would never be used |
| `integration` | Nango's integration id — its **Unique Key**, not its display name. `google-drive`, not `Google Drive` |
| `connection_id` | Which **end customer of yours** — one connection each, in your one instance. This is how one end customer's token cannot be used for another. Not one instance each; see below |
| `secret_key_file` | Optional. Where the secret key is, if not in `NANGO_SECRET_KEY` |

**The secret key is never in `guard.json`.** It is a bearer token for every
credential the instance holds — a far wider secret than any one of them — and
a config file gets copied into issues, diffs and screenshots. Same discipline
as `host_key_file` and `client_token_file`.

### What the guard asks Nango for, and what it refuses to

One call per system, at start-up:

```
GET {url}/connections/{connection_id}?provider_config_key={integration}
Authorization: Bearer {secret key}
```

and it reads exactly one field of the answer, `credentials.access_token`.

**It never asks for the refresh token.** Nango returns it only when asked
(`refresh_token=true`); the guard does not ask, and two tests hold that — one
on the URL it builds, one on the bytes a stand-in Nango actually received. So
the refresh token stays in Nango's database, encrypted at rest, and **never
enters the guard's process at all**. A credential the guard never holds is
one no bug in the guard can leak.

From there the token takes the same path a `GUARD_CRED_*` value does: into the
same store, attached only on a forward, scrubbed out of every log line and
reply. Nothing downstream can tell which source it came from, which is the
point — this cannot have added a second way for a credential to reach an
agent.

`interpolant run` strips `NANGO_SECRET_KEY` from the agent's environment,
alongside `GUARD_CRED_*` and `GUARD_HOST_KEY_HEX`. It is the widest of the
three: an agent holding it could fetch every credential for every system and
every customer, not just the one token a `GUARD_CRED_*` would have given it.

### Checking it, and revoking

```bash
interpolant credentials check                                  # one line per system
interpolant credentials revoke drivemcp.googleapis.com          # shows what it would delete
interpolant credentials revoke drivemcp.googleapis.com --yes    # does it
```

`check` asks Nango for every configured system and reports whether a token
came back. **It prints no token value** — a length and the first four
characters, enough to tell "a token arrived" from "something else arrived"
and not enough to use. `doctor` checks the parts that need no network: that a
secret key is available, and that every connection names a host the guard
actually dials.

`revoke` deletes the connection in Nango, **access token and refresh token
together**, at the only place either is stored. For a customer leaving, or a
token suspected of having leaked. It shows what it would delete and does
nothing without `--yes`, because re-authorising means that end customer
signing in again. One limit, stated on the command itself: **a guard already
running still holds the access token it fetched at start-up.** Stop it too.

### Your four systems, and which Nango integration each one is

Checked against Nango's own `providers.yaml` — the file the product reads, not
a marketing page. **All four are covered.** What differs is the auth mode,
and that decides whether a background agent with no signed-in user can work at
all.

| System | Nango integration | Auth | Agent with no user present? |
| --- | --- | --- | --- |
| **Google Drive** | `google-drive` | OAuth 2, user-delegated (`access_type=offline`, so Nango holds a refresh token) | **Needs a user to sign in once**, per end customer. Google's Workspace MCP servers do not accept service accounts with domain-wide delegation |
| **SharePoint** | `sharepoint-online-oauth2-cc` | OAuth 2 **client credentials**, against Microsoft Graph | **Yes.** App-only, no user. This is why §9 picks Graph over Microsoft's own MCP server |
| **Salesforce** | `salesforce-mcp` | OAuth 2 for MCP, scopes `mcp_api` + `refresh_token` | Needs a user to sign in once. Nango also has plain `salesforce`, `salesforce-cc` (client credentials) and `salesforce-jwt` if app-only matters more than MCP |
| **ServiceTitan** | `servicetitan` | Client credentials plus the `st-app-key` header, per tenant | **Yes.** App-only, as §9b already said |

Two notes on the entries themselves, because they change how you configure
them. `servicetitan` is a two-step auth whose token host and API host are
**per environment** — Nango asks for them as connection config
(`api.servicetitan.io` or `api-integration.servicetitan.io`), so the sandbox
and production are different connections rather than different secrets.
`google-drive` is an alias of Nango's `google` provider, so it is the ordinary
Google OAuth flow: **the OAuth client you register in Nango is the one that
must carry "Use this client for an AI-powered agent"** (§9), and a client
without that marking will authorise fine and then be rejected by the MCP
server.

### Where an official MCP server exists, and where one does not

The rule is to prefer each system's official MCP server for its actions. That
rule has a different answer per system today, and the answers are not
interchangeable:

| System | Official MCP server | What the guard does |
| --- | --- | --- |
| **Google Drive** | **Yes** — `drivemcp.googleapis.com`, and Google *requires* it from 1 February 2027 for external AI agents (§9) | Nango supplies the OAuth token; the guard calls the MCP server itself, through its own allowlist of tools (§9). Nango has no `google-drive-mcp` integration, and it does not need one — the token is the same Google OAuth token either way |
| **Salesforce** | **Yes** — Nango ships `salesforce-mcp` as a first-class MCP integration, and Salesforce hosts the server itself | Prefer it over the REST API. **Reachable through the guard by configuration:** the `mcp` block (§9b), with a worked example in the wheel. Untested against a live org -- the argument names are a guess |
| **SharePoint / Microsoft** | Work IQ exists, and is the wrong path: **public preview, and delegated auth only**, so a background agent cannot call it (§9) | **Microsoft Graph**, mapped with declared actions (§9b). `sharepoint-online-oauth2-cc` is app-only, which is exactly what Work IQ is not |
| **ServiceTitan** | **None** | Declared actions over HTTP (§9b), with the example that ships in the wheel |

So: an official MCP server is preferred where one exists *and* a background
agent can authenticate to it. For two of these four, one or the other is
false today, and configured HTTP routes are not a workaround in those cases —
they are the supported path.

### One Nango instance for your whole company, and a connection per end customer

The word "customer" means two things on this page, and getting them the wrong
way round here is a security mistake rather than a wording one. So, plainly:

| | |
| --- | --- |
| **One Nango instance** | **Yours** — one for your company, running in your environment, holding the sign-ins of **all** of your own end customers |
| **One Nango connection** (`connection_id`) | **Per end customer.** Dozens, hundreds, as many as you have. This is what keeps one end customer's token from being usable for another |
| **Never shared** | Two different companies that both use Interpolant never share a Nango instance. Yours holds your end customers' tokens and nobody else's |

So: **not** an instance per end customer — that would be absurd operationally
and nothing here asks for it. And **not** one instance that we run with
several companies' tokens in it — that is the arrangement to avoid, and the
reason is Nango's own.

Nango says a self-hosted instance *is intended for a single organization*,
and that accounts on one instance *are not designed or hardened as a security
boundary between users who don't trust each other*. Instance-level
configuration, the secret key included, is shared across accounts on it. The
boundary Nango does claim is **between connections**, which is the one that
has to hold for your end customers; the boundary it does not claim is between
accounts, which is why that is not where a line between two companies goes.

Your end customers' credentials therefore never leave your environment, and
we never hold them.

### What it does not do yet: refresh mid-task

The token is fetched when the guard starts. A guard is bound to one task and
a task is short, so a fresh token normally outlives it; if one does not, the
provider's 401 is reported as a 401, as it is today.

This is not a matter of calling the fetch in a loop. The credential store is
what the log and reply scrub subtract, so replacing a token in it would stop
the **old** token being scrubbed from a line written moments earlier.
Whatever does mid-task refresh has to keep every token it has ever held in
the scrub set while attaching only the current one.

### Two things to settle before you deploy it

* **Egress.** The guard now opens an outbound connection it did not make
  before, to your Nango. A deployment that restricts the guard's egress has
  to allow it. See [`MODAL.md`](MODAL.md).
* **Licence.** Nango is **Elastic License 2.0**, which restricts providing
  the software to third parties as a hosted or managed service. You running
  it in your own environment is the ordinary permitted case, and it is the
  arrangement this section describes. If you want *us* to run it for you,
  that is the case to check with your own counsel first — we have not.

---

## 9. Real connectors

**[built, never run against Google]** for Google Drive and Gmail, through
**Google's own Workspace MCP servers**. Slack is next; QuickBooks after it.

Precisely what that means, because this is the row most worth being exact
about: the guard builds the request, makes the TLS connection, checks the
certificate against the host, holds the credential, filters the reply and
logs the decision — and every one of those steps has only ever been exercised
against a stand-in on loopback. Nobody has pointed it at `drivemcp.googleapis.com`
with a real token. Expect to find things on the first real call; that call is
the test, and the first design partner's test account is where it happens.

**Where the token comes from.** Either a self-hosted Nango, which does the
sign-in, stores the token per end customer and refreshes it
([§8b](#8b-credentials-from-a-self-hosted-nango)) — this is the path to use —
or `GUARD_CRED_*`, holding a token you obtained some other way. Either way the
guard fetches or reads it **once, at start-up**: a task that outlives its
access token gets the provider's 401, and the guard does not renew it
mid-task.

Until 2026-12-15 this paragraph read "there is no OAuth flow", which was
true then and is not now.

```json
"connectors": {
  "drive": "google-drive",
  "mail":  "gmail"
},
"upstreams": {
  "drivemcp.googleapis.com": "tls",
  "gmailmcp.googleapis.com": "tls"
}
```

```bash
GUARD_CRED_drivemcp_googleapis_com=...  GUARD_CRED_gmailmcp_googleapis_com=...
```

The provider is `"mock"`, `"google-drive"` or `"gmail"`. A system you do not
name is `"mock"`, and its requests leave exactly as the route table built
them.

### Why Google's servers and not the REST API

Google's Workspace AI Tools Addendum requires it. From **1 February 2027**,
external AI agents or similar access tools reaching Workspace data must use
Google's Workspace MCP servers or CLI; agents calling the REST APIs directly
are limited to Standard Tier quotas whatever tier you bought. Since
**11 November 2026** the servers reject OAuth clients not marked agentic.

The guard stays in the data path either way: it makes the TLS connection,
holds the credential, and renders the exact bytes. Only the shape of the
request changed — one `tools/call` to `/mcp/v1` instead of a REST path.

### Your OAuth client must be marked as an AI agent

In Google Auth Platform → Clients, turn on **"Use this client for an
AI-powered agent"**. Without it the MCP servers reject the request.

**Service accounts with domain-wide delegation cannot use the Workspace MCP
servers.** They are not managed under Auth Platform → Clients and so cannot
carry the agentic marking. If your platform signs in as a service account
and impersonates users — which is the normal design for an agent company —
**that design does not reach these servers**, and you need user-delegated
OAuth per customer instead. Plan for it before a pilot, not during one.

### Two names, and why both

`"drive"` is what your **policy** calls the system; `drivemcp.googleapis.com`
is where the request is **sent**. They are deliberately separate:

* A rule saying `resource.system == "drive"` keeps meaning what it meant
  when you point the same workflow at the real Google. Pointing a workflow at
  a real API must not silently change which rules apply to it.
* `upstreams` and `GUARD_CRED_*` are keyed by the hostname dialled, because
  that is the name the certificate is checked against.

Moving from mock to real Google is one line in `connectors`, plus re-keying
the upstream and the credential. **No policy change**, and the log still says
`file.read`.

### Which tools the guard can reach

An **allowlist**, never a passthrough. The tool is named in the guard and
every argument is built by the guard.

| Action | Tool called |
|---|---|
| `file.list` | `search_files`, narrowed to one folder |
| `file.read` | `read_file_content` |
| `file.create` | `create_file` (metadata only) |
| `file.write` | `upload_file_revision` |
| `email.send` | `create_draft` — **a draft, nothing is sent** |

**Everything else these servers advertise is unreachable.** That matters
more than it sounds: Drive's server advertises 18 tools including
`share_file`, `trash_file` and `update_file`, and Gmail's advertises 30
including `send_message`, `reply` and `forward`. None of them has a branch
in the guard, so none can be called, whatever a policy says.

`email.send` creating a draft is a **policy choice, not a missing tool** —
`send_message` is right there with the same typed recipients. Drafts mean a
person opens Gmail and presses send. Tell us if you want sending and it is
one line.

Two tool choices worth knowing:

* `file.write` is `upload_file_revision`, not `update_file`. `update_file`
  carries no content at all — it is title, `starred`, `readOnly`,
  `writersCanShare` and `parentId`, and that last one *moves the file*.
* `file.create` sends no content, though `create_file` would accept it in
  the same call. Creating and writing stay two actions so they stay two
  permissions.

### Drive ids are not paths

**This changes how you write a Drive scope file.** A Drive file is
`1a2bJOB1042` — a flat opaque id with no parent inside it. `under` cannot
tell whether it sits in a folder, so `under` on Drive ids admits exactly the
one file whose id equals the task's value.

Bind `path` with `in_list` and give the task the **list of ids it may
touch** — files to read or write, folders to create in, newline-separated,
each with a leading `/`:

```json
{ "actions": ["file.read", "file.create", "file.write"], "key": "path", "rel": "in_list" }
```

```bash
interpolant run --scope account_id=ACME --scope path='/1a2bJOB1042
/1a2bFOLDER' -- python agent.py
```

A newline inside the value is how a list is given; the quotes are the shell's,
not ours. `interpolant token` takes the same `--scope`.

**Correction (2026-12-15):** this example used to read `--val path=...`.
There is no `--val` flag and there never was — the CLI takes `--scope
key=value` and refuses anything else by name, so following this page as
written produced `unexpected argument "--val"`. Found by writing
a live Drive test against this page rather than against the source.

`policies/examples/google-drive/` is a working example.

### What a Drive listing gives back

* **Shortcuts pointing out of scope are removed**, even when the shortcut
  itself is in the task's list. A shortcut is a row with its own id and a
  `shortcutDetails.targetFileId`; judged on its own id it looks fine, and
  relaying it would name the file it points at, say that file exists, and
  hand over an id to try. A shortcut whose target *is* in scope stays. One
  pointing at a URL rather than a file is removed: there is no file id to
  judge, and a file scope says nothing about a URL.
* **The page token is not relayed.** An agent cannot send one back — the
  route table refuses any target containing `?` — so it would be a key to a
  door with no handle. A listing is capped at Drive's own maximum of 1000
  rows per folder; **a folder with more than 1000 children lists only the
  first 1000**, and the guard does not yet follow the pages for you.
* **Content snippets are turned off.** `search_files` would otherwise put a
  slice of each file's *content* in a listing. Out-of-scope rows are removed
  anyway, so this is depth rather than the defence — but a listing should
  not be a read.
* **Rows outside the task's list are removed**, using the same
  relation the decision uses, so the filter and the decision cannot
  disagree.

A reply whose shape the guard does not recognise is **not relayed at all**:
the agent gets a 502 and the log says why. This filter, unlike a denial,
fails silently when it is too permissive — nobody notices extra rows — so
every uncertain row resolves the other way.

### SharePoint: Microsoft Graph, not Microsoft's MCP server

Asked and answered, because the choice is not obvious and it goes the other
way from Google.

For Google, the vendor's MCP server is the only supported route (§9 above).
For **SharePoint it is the opposite: use Microsoft Graph through a configured
HTTP mapping.** Microsoft's first-party option is the SharePoint tools in
**Work IQ**, and per
[Microsoft's own documentation](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/sharepoint-iq)
it is **public preview** and carries four administrative gates, each of which
your customer's tenant admin has to clear before an agent works:

* Work IQ enabled for the organisation;
* admin consent for `WorkIQ.Read`, or `WorkIQ.Act` to do anything;
* tenant policy allowing each SharePoint action you need;
* **usage-based billing** through Copilot Credits, with the calling users on a
  spending policy that includes the Work IQ API. (Access is *not* gated on a
  Microsoft 365 Copilot licence, which is what several third-party write-ups
  say — the billing is separate and it is per-use.)

And the one that decides it:
[**Work IQ does not support application-only authentication**](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/work-iq).
A background agent with no signed-in user cannot call it at all.

That is the same constraint Google's servers impose, for a different reason,
and it is worth noticing that **two of the three major providers now refuse
app-only access for agents.** Plan for user-delegated OAuth per customer as
the normal case rather than the exception.

Graph needs an ordinary Entra app registration, supports app-only where your
own policy allows it, and — once a system's routes are configuration — needs
no change here to add. What you give up by choosing it: there is no tool list,
so `interpolant-toolpin` has nothing to pin, and you declare each Graph route
you intend to use instead of inheriting a vendor's tool surface. That is more
to write and it is also the thing that makes the allowlist explicit.

### Pin the tool list: `toolpin`

**A hosted server has no version to pin.** Google and Slack change their
tool lists when they like, and the first you would know is a call behaving
differently. So pin what the server advertises, and check it.

```bash
curl -sS -X POST https://drivemcp.googleapis.com/mcp/v1 \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' > drive-tools.json

interpolant-toolpin --server google-drive --from drive-tools.json --write policies/toolsets.json
interpolant-toolpin --server google-drive --from drive-tools.json --check policies/toolsets.json
```

`tools/list` needs no credential, so this is safe to run in CI.

What is pinned is each tool's **name and input schema**. Not its
description: the guard reads none of it and builds every argument itself, so
a reworded sentence changes nothing, and a check that fires on prose is one
people learn to re-pin without reading.

Two outcomes, deliberately different:

* **A tool the guard calls changed or vanished** → the actions using it are
  refused, and `--check` exits 1. The mapping was written against a contract
  that no longer holds.
* **Any other tool changed, appeared or vanished** → reported, `--check`
  exits 0, nothing is refused. The allowlist cannot reach it, so it is news.

Run `--check` in CI. When it exits 1, read what changed before re-pinning —
re-pinning without reading is the only way this check fails.

### Usage: Google's limits

Google allows **5,000 requests per day, per project, per product** (Drive
and Gmail count separately). Some tools cost more than one request.
Charging for use above the daily free allowance is reported to start
**1 April 2027**.

Reading usage back from Google is **[not built]**; the dashboard's limits
view counts what the guard itself sent, which is a floor rather than
Google's own number.

### What Drive's scopes cost you

`https://www.googleapis.com/auth/drive.file` is the only **non-sensitive**
Drive scope, and it covers only "files that you open with an app or that the
user shares with an app" — **it cannot see a folder you already have.**
Everything that can (`drive.readonly`, `drive.metadata.readonly`, `drive`)
is **restricted** and needs a Google security assessment for a public app.

Three ways through, and the choice is yours before a pilot starts:

1. the user picks the files through the Google Picker, so `drive.file`
   covers them;
2. the agent works only in a folder the app itself created;
3. the app goes through Google's assessment.

Gmail's `gmail.compose` scope, which `create_draft` needs, is **sensitive**
rather than restricted — a lighter review than Drive's.

---

## 9a. Run an MCP server behind the guard (stdio)

**[built]** — and this is the path the bookkeeping demo uses.

Name the agent's own MCP servers in `guard.json` and the guard starts each
one as a child process, offers their tools as `<server>__<tool>`, and
**decides about every call before the server hears it**.

```json
"servers": {
  "books": { "command": "python3", "args": ["/path/to/books_server.py"] }
}
```

### The environment a server is started with

**Read this before you deploy a proxied server into a container.** It is the
one thing about this path that fails quietly.

The guard starts each server as its own child process, so the server gets
**the guard's own environment, plus exactly what that server's `env` block
names**. What it does *not* get is the environment of whatever used to start
it:

* A desktop MCP client started the server with the client's environment and
  expanded placeholders like `${env:GITHUB_TOKEN}` or `${input:token}` itself.
  The guard does neither. `interpolant init` copies your client's entry
  **verbatim**, so a placeholder arrives at the server as that literal text.
* In a container the guard's environment is whatever the container was
  started with. A secret attached to a different container, or exported in
  the shell you built the image from, is not there.

The failure this produces looks like nothing is wrong. The server is a
process and starts fine; the MCP handshake succeeds; the tool list arrives;
the guard prints `ENFORCING`; and then every call fails *inside the server*,
as that API's own error. Nothing was denied and nothing is in the decision log
to explain it, because from the guard's side each call was allowed and
answered.

So name what the server needs — and for a credential, name **where it comes
from** rather than writing it here:

```json
"servers": {
  "github": {
    "command": "/usr/local/bin/github-mcp-server",
    "args": ["stdio"],
    "env": {
      "GITHUB_PERSONAL_ACCESS_TOKEN": "$env:GITHUB_TOKEN",
      "GITHUB_HOST": "https://github.example.com"
    }
  },
  "books": {
    "command": "python3",
    "args": ["/srv/books_server.py"],
    "env": {
      "BOOKS_API_KEY": "$file:/run/secrets/books_api_key",
      "BOOKS_BASE_URL": "https://books.internal"
    }
  }
}
```

### Where a credential may come from

**[built]** A value in an `env` block may be the value, or it may say where
the value is. `guard.json` is a config file in the project: a credential
written in it is a credential an agent that can read files can read, and
that is the one thing this program exists to prevent. So:

| Written as | Read from | Use it when |
| --- | --- | --- |
| `$env:NAME` | the guard's own environment | a platform secret: `modal.Secret`, a Kubernetes secret, `systemd` `LoadCredential`, your CI's secret store |
| `$file:/path` | a file, which **must be readable by its owner alone** | the agent runs as another user, or your platform mounts secrets as files |
| `$keychain:SERVICE` | the OS keychain (`security` on macOS, `secret-tool`/libsecret elsewhere) | a laptop, where the alternative is a file in a repository |
| `$plain:VALUE` | the value itself, said deliberately | it is not a credential but is named like one |
| anything else | the value itself | it is not a credential: a base URL, a log level |

Four things this does and does not do, stated exactly:

* **The value never appears in a report, a log line or an error.** Everything
  that fails names the variable and the source and stops there.
* **`$env:` keeps the credential out of the file; it does not keep it from a
  process that can read the guard's environment.** On the direct path the
  guard is the parent, so `interpolant run` strips every variable your `env`
  blocks read with `$env:` out of the agent's environment — the same thing it
  does for `GUARD_CRED_*`, and it prints what it kept out. **In the MCP
  topology the agent's client starts the guard**, so the guard's environment
  *is* the agent's and there is nothing to strip; `run` warns when it sees
  this. `$file:`, on a file only the guard's user can read, is the source
  that holds there — as is running the agent and the guard in separate
  containers ([MODAL.md](MODAL.md) §1).
* **The server itself gets the value, because it has to.** The guard puts it
  in that child process's environment. What these sources change is what is
  *written down*, not what a running process holds.
* **A source that cannot be read is a guard that does not start.** Fail
  closed: a server handed the literal text `${env:TOKEN}` as its token runs
  perfectly and fails every call, which is worse than not starting.

`interpolant doctor` reports a credential written in plain text as **BAD**,
by name, with the sources it could use instead. It decides from the variable's
*name* — `TOKEN`, `SECRET`, `PASSWORD`, `APIKEY`, `API_KEY`, `CREDENTIAL`,
`PRIVATE_KEY`, `ACCESS_KEY`, `AUTH`, `KEY`, and `PAT` as a whole word — and
says so in the finding, so it is predictable. `$plain:` is how you say that
one of those is not a credential. `init` says the same thing at the moment it
copies your client's entry, and `mcp-guard` warns at start-up; the guard does
**not** refuse, because a release that refused would stop every project set
up the way the last one documented.

Two more things `doctor` does here, both from §33:

* **It starts every configured server and shakes hands with it**, so a server
  that cannot run, or that exits because a variable is missing, is a `BAD`
  line before a client ever connects — with the server's own stderr quoted
  and its `env` block named. `doctor --no-servers` skips that if you do not
  want the processes started.
* **It says when a server's `env` block names nothing**, because "it inherits
  whatever started the guard" is a fine answer on a laptop and almost never
  the one you want in a container. `mcp-guard` says it too, at start-up.

Still not built, and worth knowing: the guard has no vault of its own.
`secrets move` — the guard holding a server's credential and handing it over
per call — is milestone 7, and is not built.

### Enforced or observed, per server

A server is enforced when the guard has an **argument mapping** for it. The
mapping turns `(tool, arguments)` into an action in the guard's vocabulary;
the route table then fills in the scope attributes, exactly as it does for
an HTTP request. Mappings live in `guard::toolmap` and today cover one
server, `books`.

Any other server the guard fronts is **observe-only**: the call is recorded
on the same hash chain and is not blocked. The start-up banner says which is
which, in these words:

```
mcp-guard: ENFORCING on books: every tool call is decided, and a tool with
           no mapping cannot be called.
mcp-guard: OBSERVING ONLY on time, fetch -- no policy is asked and nothing
           is blocked.
```

Do not infer enforcement from the fact that the guard is in the path. Read
that line.

### Mapping your own server's tools: the `tools` block

**[built]**

Until recently a server the guard had no Rust mapping for was **observe-only**:
every call on the hash chain, no policy asked about any of them. The way out
was to port the agent to HTTP, which is the rewrite a guard is adopted to
avoid. It is configuration now, in the same declarations file as §9b:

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

Keyed by the **server name your `guard.json` gives**, and `tool` is the name
the server itself lists, *before* the proxy's `<server>__` prefix.

| Field | |
| --- | --- |
| `tool` | The tool's own name, as the server lists it. |
| `action` | What it counts as. Checked at start-up against what `target` really routes to. |
| `method` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` — how the route table tells a read from a write. |
| `target` | Where `{name}` is filled by the **tool argument** called `name`. |
| `body` | Tool arguments copied into the request body. Everything else the agent sent is dropped. A `GET` may not use it. |

**Why there is a path in here at all**, when your tool has no URL: the route
table is the one thing that turns a request into an action and its scope
attributes, and it stays that way. A mapping that went straight from tool
arguments to scope keys would be a second place a scope key could come from,
and two such places disagree eventually. So the chain is: tool argument →
`{hole}` in `target` → the `match` of a route in `routes` → a scope key. For
a stdio server the target is **internal and nothing is ever sent to it** — it
is the name the policy and the route table know the action by.

That also means a declared tool needs a `routes` entry for its action, which
it would have needed anyway.

### What start-up refuses

The guard does not start if:

- a tool's `target` **routes to a different action** than the mapping claims.
  This is the one worth the check: a tool counting as the wrong action is the
  mistake nobody sees, because everything still works and the policy is about
  something else.
- a `target` routes nowhere — it could never be called, and the message says
  to add the route.
- a `{hole}` names nothing that could be a tool argument, or appears twice.
- an argument is both a hole and a `body` field. One argument goes to one
  place, or the policy sees it twice and the two could differ.
- `body` is used with a `GET`.
- a server's list is empty. A server with one entry refuses every tool not
  listed, so an empty list would refuse everything — far more often a
  half-finished edit than an intention.

### A mapping is an allowlist

A tool with no entry in the mapping **cannot be called** — not "is called
unpoliced". A server that grows a `delete_everything` tool next week grows
it out of reach, and the drift pin (§9) is what tells you it appeared. This
holds for a declared mapping exactly as it does for a built-in one: once a
server has any entry, the tools you listed are the tools there are.

A server with **no** mapping at all is still observe-only, and `mcp-guard`
says so by name at start-up, now with the one line saying what to do about it:

```
mcp-guard: OBSERVING ONLY on northwind-mail -- no policy is asked and nothing is blocked.
mcp-guard:   To decide about northwind-mail, map its tools in `tools` in this bundle's
             declared-actions.json. See CUSTOMER_INTERFACE.md section 9a.
```

### What a refusal looks like, and how to tell "wait" from "no"

The tool call comes back as a normal MCP result with `isError: true` and
`structuredContent.status` saying which kind of failure it was. **Four
statuses, and they call for different behaviour** — branch on `status`, never
on the text.

| `status` | What happened | What an agent should do |
|---|---|---|
| `pending_approval` | the policy holds it for a person | wait, then call again |
| `denied` | the guard said no | do not retry; try something else or stop |
| `tool_error` | **the guard allowed it and the tool itself failed** | read the message — it is the system's own |
| `no_answer` | allowed, and no tool result came back | check `may_have_happened` before retrying |

Waiting on a person:

```json
{
  "content": [{"type": "text",
    "text": "vendor.create needs a person's approval. A person can approve or deny it at http://127.0.0.1:8781/ (it needs the approver token, which this agent does not have and should not ask for). The guard is holding the call until then; call again after it is approved."}],
  "structuredContent": {"status": "pending_approval", "action": "vendor.create", "hold_id": 1},
  "isError": true
}
```

Refused outright:

```json
{
  "content": [{"type": "text", "text": "the policy does not permit bill.post here"}],
  "structuredContent": {"status": "denied"},
  "isError": true
}
```

**The tool's own failure, which is not the guard's doing:**

```json
{
  "content": [{"type": "text",
    "text": "the ledger is closed for the 2026-03 period; reopen it in Settings or post to the current period"}],
  "structuredContent": {
    "status": "tool_error", "guard": "allowed",
    "server": "ledgerco", "tool": "void_invoice",
    "code": -32000, "data": {"period": "2026-03"}
  },
  "isError": true
}
```

That content is **the server's text, word for word**, with nothing of the
guard's mixed into it — what an agent would have read with no guard in the
way. `code` and `data` come through where the server sent them, because
servers put the actionable part in `data`. This matters more than it sounds:
before 0.2.3 the guard replaced such a message with its own refusal, so an
agent retried calls that could never work and advised its user from a
sentence the guard had written rather than the one the system sent. A server
may report a tool failure either as a JSON-RPC error or as a result carrying
`isError` — both arrive intact, and both are logged the same way.

A **protocol** error from the server — one of JSON-RPC's own codes, such as
`-32601 no such method` — is deliberately *not* a `tool_error`. It means the
guard and the server do not agree on what exists, so nothing ran. It comes
back as `no_answer` with `may_have_happened: false`, which says the call did
not happen and a corrected one is safe. `may_have_happened` is `true` only
when nobody can say: a timeout, or a server that died mid-call.

The text of a **denial** names the action and the reason and nothing else: an
agent learns that it may not, not what is there. The text of a `tool_error`
is not the guard's to edit.

The HTTP front end says the same things with `202` and a `hold_id` for a hold,
and `403` for a denial.

### Listings are cut down, in both copies

An MCP result carries its rows **twice**: once in `structuredContent` and
once as text in `content`. The guard filters both, and rebuilds the text
part from what survived. A reply whose scope cannot be decided is not
relayed at all.

### Approving at the terminal: `INTERPOLANT_APPROVE_AT_TERMINAL`

For a demo, or for somebody running the guard in their own shell:

```bash
INTERPOLANT_APPROVE_AT_TERMINAL=1 mcp-guard --config guard.json
```

A held action then prints on the guard's **controlling terminal** (not
stdin, which is the MCP stream) and waits for `y`. Anything else refuses,
and so does end-of-input. With no controlling terminal — a desktop client, a
service manager, CI — nothing is asked and the action stays held, so a tool
call never blocks on a person who is not there.

The signing key never leaves the guard: the approver answers about one shown
action, and the guard mints and verifies the approval itself. It is good
once, and recorded in the ledger when it is used.

**This is a demo convenience.** It approves whoever is at the agent's
keyboard, which in a real deployment is often the agent's own operator. Real
approvals belong out of band — see the next section, which is where they go.

### Approving without a terminal: the approvals door

A container has no terminal. Until 0.2.3 that meant an action the policy held
in a cloud deployment could never be answered by anybody: the guard reported
`ENFORCING`, the agent waited, and nothing on earth could say yes.

A guard now opens a **second listener** that a person answers at.

```json
"approvals": {
  "listen": "127.0.0.1:8781",
  "token":  "$file:.interpolant/approver.token"
}
```

`interpolant init` writes that block and generates the token. Then:

```bash
open http://127.0.0.1:8781/          # sign in: any user name, the token as the password
```

The page lists every held action with what it is — the action's name, the
method and path, the task's scope attributes, and the request body — and two
buttons. There is no script on it.

**It is a second door with a second credential, and that is the whole
point.** Your agent holds the caller token and can reach the guard; if
approving were a route on the guard's own listener, the agent would approve
its own held actions and a hold would mean nothing. So:

* a separate address, which your agent's egress policy does not allow;
* a separate credential — the **approver token**, which the agent is never
  given — required on every request, loopback included. In a shared container
  the agent is local too, so "local" proves nothing;
* nothing is sent in. A caller says *which hold*; the guard reads the action
  out of its own list and signs it with its own key, exactly as the terminal
  approver does.

What an approval buys is unchanged: **one exact action, body included, once.**
It is minted for this task, it expires, and the ledger records it when it is
used.

Every row carries a digest of the action it shows, and a button posts that
digest back. If the hold list has moved on, the guard refuses and draws the
page again — an id alone would let a click land on whatever is at that id by
the time the click arrives.

**Deny** takes the action off the list and writes down who said no. It does
not make the action fail in some new way: a held action was already not
happening, and nothing here can make it happen. If the agent asks again, it is
held again and appears again — which is the truth, because the agent is still
asking.

For a script, the same door speaks JSON:

```bash
curl -H "Authorization: Bearer $(cat .interpolant/approver.token)" \
     http://127.0.0.1:8781/api/pending
# {"task_id": "...", "mode": "enforce", "pending": [{"id": 1, "digest": "…", "action": "…", …}]}

curl -u "dana:$TOKEN" -d "id=1&digest=$DIGEST" http://127.0.0.1:8781/approve
```

**It speaks plain HTTP.** The approver token crosses the network in a header,
so keep it on loopback and reach it with an SSH port-forward
(`ssh -L 8781:127.0.0.1:8781 …`), or put TLS or a tunnel in front of it.
`interpolant doctor` says so when it is bound anywhere else, and warns when no
door is configured at all.

**Slack buttons are not built.** They are the obvious next step and the
plumbing here is what they would post to; what is missing is the signature
verification and a workspace to test it against, and shipping that untested
would be worse than not shipping it.

## 9b. Add your own system: declared actions

Everything above works on the systems the guard ships with. Your own systems --
ServiceTitan, Salesforce, your application's API -- have verbs this vocabulary
has never heard of, and you add them in configuration. **No code change, and no
release of ours.**

A declaration does three things at once: it defines the action, says which
scope keys it carries, and says which of your routes it is.

### From nothing to a working call, in six steps

The whole loop, so the detail below has somewhere to attach. The example is a
field-service API with a tenant id in the path; substitute your own.

```bash
# 1. Write the declarations file (format below) next to your policies.
#    Say which actions exist, which scope keys they carry, and which of your
#    HTTP routes each one is.
$EDITOR .interpolant/policies/declared-actions.json

# 2. Pin it. `init` already wrote an empty declarations file and pinned it,
#    so this approves the edit you just made: it prints the old digest, the
#    new one and what the file now declares, and refuses a file that does
#    not parse. (By hand: sha256sum the file into the tenant's
#    `actions_sha256`. Both `actions` and `actions_sha256`, or neither.)
interpolant acknowledge servicetitan.job.read --repin-actions

# 3. Try to start. The guard refuses every declared action the ceiling does
#    not name, and lists them. This is expected on the first run.
interpolant doctor

# 4. Acknowledge the ones you mean to allow. It prints the exact Cedar it
#    would append and writes nothing until you name the action twice.
interpolant acknowledge servicetitan.job.read
interpolant acknowledge servicetitan.job.read --yes servicetitan.job.read

# 5. Permit it in the workflow policy -- the ceiling only stops bounding it,
#    it does not grant it. Your policy is what grants it.
$EDITOR .interpolant/policies/workflow.cedar

# 6. Run, with the task's scope binding every key the action carries.
interpolant run --scope st_tenant=42 --scope job_id=7 -- python agent.py
```

The agent then calls the guard at `/servicetitan/...` and the guard calls your
API. Three things have to agree for the call to go through, and a refusal
names which one did not:

| | |
| --- | --- |
| The **ceiling** does not forbid the action | step 4 |
| The **workflow policy** permits it | step 5 |
| The **task's scope** binds every key the action carries | step 6 |

Most first-run surprises are step 4 or step 6. Step 4 is covered below under
"A declared action is denied until the ceiling names it"; step 6 shows up as
a refusal naming the key that was not bound.

### The file

```json
{
  "scope_keys": ["st_tenant", "job_id"],
  "actions": {
    "servicetitan.job.read": {
      "system": "servicetitan",
      "keys": ["st_tenant", "job_id"],
      "group": "read"
    },
    "servicetitan.job.schedule": {
      "system": "servicetitan",
      "keys": ["st_tenant", "job_id"],
      "group": "write"
    }
  },
  "routes": {
    "servicetitan": [
      { "method": "GET",
        "match": "/jpm/v2/tenant/{st_tenant}/jobs/{job_id}",
        "action": "servicetitan.job.read" },
      { "method": "POST",
        "match": "/jpm/v2/tenant/{st_tenant}/jobs/{job_id}/appointments",
        "action": "servicetitan.job.schedule",
        "attrs": { },
        "body": ["start", "technicianId"] }
    ]
  }
}
```

| Key | Meaning |
| --- | --- |
| `note` | Free text, ignored. JSON has no comments, and a note in a README is a note nobody copies with the file. |
| `scope_keys` | Scope keys these actions use, beyond the built-in `account_id`, `path` and `recipient_domains`. A task's scope binds these the same way, and `interpolant run --scope st_tenant=42` sets one. |
| `actions.<name>.system` | What a **policy** calls the system. This is Cedar's `resource.system`. It is not where requests are sent -- `upstreams` says that. |
| `actions.<name>.keys` | The scope keys this action carries. Every one must be in `scope_keys`, and the task's scope must bind every one, or the action is outside the task's scope and refused. |
| `actions.<name>.group` | `read` or `write`, so a rule can say "read anything in this system". |
| `routes.<system>` | Keyed by the **first path segment agents call**. An agent calls `/servicetitan/jpm/v2/...`; `match` is the path after that segment. |
| `match` | Your path, with `{name}` holes. A hole catches exactly one segment and never a `/`. |
| `attrs` | Where each key comes from, when it is not a path hole of the same name. `{hole}` takes a path capture; `$body.field` takes a top-level body field (your API's spelling, so `technicianId` is fine). |
| `body` | Body fields carried through, by name. **Anything else the agent sent is dropped.** The body the guard decides about is the body it builds. |

### Pin it, like everything else

Declaring an action grants a capability, so it is pinned exactly as a ceiling
is. In `tenants.json`:

```json
{
  "partner": {
    "ceiling": "ceiling.cedar",
    "ceiling_sha256": "<hex>",
    "schema_sha256": "<hex>",
    "actions": "declared-actions.json",
    "actions_sha256": "<hex>"
  }
}
```

Give both `actions` and `actions_sha256`, or neither. An edit nobody re-pinned
stops the guard rather than quietly widening what an agent may do.

### A declared action is denied until the ceiling names it

This is the one part that will surprise you, so it is worth the paragraph.

A company ceiling works by `forbid`. A brand-new action is therefore one no
existing ceiling has an opinion about -- and if silence meant permission,
declaring `servicetitan.job.schedule` would hand out a capability the ceiling
was written before and never bounded. So the guard refuses a declared action
the ceiling does not name, and says so at start-up:

```
guard-http: 2 declared action(s) are REFUSED because the ceiling does not name them:
  servicetitan.job.read, servicetitan.job.schedule
guard-http: run `interpolant acknowledge <action>` to allow one, or add it to the ceiling by hand.
```

Acknowledging one is a single command. It prints what it would allow and
writes nothing until you name the action again:

```
$ interpolant acknowledge servicetitan.job.schedule --tenant partner
Tenant      partner
Ceiling     /etc/interpolant/policies/ceiling.cedar
Action      servicetitan.job.schedule (write, system "servicetitan")
Scope keys  st_tenant, job_id
Reached by
    POST /servicetitan/jpm/v2/tenant/{st_tenant}/jobs/{job_id}/appointments

This rule will be APPENDED to the ceiling:

@id("acknowledged-servicetitan-job-schedule")
permit (principal, action == Custom::Action::"servicetitan.job.schedule", resource)
when { resource.system == "servicetitan" };

A task still reaches this action only if its workflow policy permits it AND the task's
scope binds st_tenant and job_id. This lifts the ceiling; it does not grant anything by itself.

Nothing was written. To apply it:
    interpolant acknowledge servicetitan.job.schedule --tenant partner --yes servicetitan.job.schedule
```

With `--yes` it appends the rule and re-pins `ceiling_sha256` in the same step
(a ceiling whose digest no longer matches stops the guard). It can only ever
add a `permit` for an action your declarations already define: it cannot remove
a `forbid`, change an existing rule, or name an action nobody declared. It
will not even read a declarations file whose digest does not match.

### Writing policy about a declared action

Declared actions live in their own Cedar namespace, `Custom`, generated from
your declarations and **appended** to the shipped schema, which is left byte
for byte as it was pinned. So a rule about one is visibly a rule about
something you declared:

```cedar
@id("read-jobs")
permit (principal, action == Custom::Action::"servicetitan.job.read", resource)
when { resource.system == "servicetitan" };

@id("schedule-with-a-dispatcher")
permit (principal, action == Custom::Action::"servicetitan.job.schedule", resource)
when { context.user.roles.contains("dispatcher") };
```

`action in [Custom::Action::"read"]` covers every action you declared with
`"group": "read"`.

Your declared keys are resource attributes, so `resource.job_id == "7"` works.
A key an action does not carry reads as the empty string, so such a rule does
not match -- a `permit` does not fire and a `forbid` does. What actually bounds
a declared action is the scope binding the decision step checks, not the
attribute.

### What the guard checks at start-up

All of it, before the first request, so a mistake is found where somebody is
looking rather than as a denied call days later:

* the declarations file matches its pinned digest;
* no declared action or scope key redefines one the guard ships (rules are
  written about those names and must keep meaning what they meant);
* every key an action carries is filled by its route -- a key nothing fills
  would reach the policy empty, and an empty value in a scope comparison is
  "allowed by accident";
* every fill names a source that exists: a `{hole}` the `match` captures, or a
  body field;
* every route names a declared action;
* unknown fields are refused rather than ignored, so `"rotues"` is an error.

Any of these stops the guard.

### Example: ServiceTitan

**Untested against the live API.** The shape below is from ServiceTitan's
published documentation, not from a call we made. Treat it as a starting point
and check it against your own tenant.

Two things worth copying from it:

* **The tenant id is a path segment** in ServiceTitan's API
  (`/jpm/v2/tenant/{tenant}/jobs`). Declaring `st_tenant` as a scope key is what
  turns it into a boundary: a task scoped to one tenant cannot read another
  tenant's jobs, and nobody had to add a `st_tenant` field to the guard.
* **ServiceTitan uses OAuth 2.0 client credentials** plus an app key, so unlike
  Google's and Microsoft's MCP servers (below) it does accept app-only auth.
  A background agent needs no per-user consent. The credentials go in the
  guard, as all credentials do.

That example ships with the wheel, so you can copy it rather than retype it:

```bash
cp "$(interpolant policies)/examples/servicetitan/declared-actions.json" .
```

### SharePoint: use this, with Microsoft Graph

**Declared actions are the answer for SharePoint.** Map Microsoft Graph with
`routes` rather than using Microsoft's own MCP server: Work IQ's SharePoint
tools are public preview and, decisively, **do not support application-only
authentication**, so a background agent with no signed-in user cannot call
them. Graph needs an ordinary Entra app registration and supports app-only.
The full reasoning, with Microsoft's own documentation cited, is in
[§9, "SharePoint: Microsoft Graph, not Microsoft's MCP server"](#sharepoint-microsoft-graph-not-microsofts-mcp-server)
— it is not repeated here, because two copies of an answer drift and then a
reader cannot tell which is current.

### Add an MCP server: the `mcp` block

**[built]**

Section 9 describes Drive and Gmail, whose MCP calls are built in Rust inside
the guard. This is the same thing as configuration, and it is how you add a
system whose API is an MCP server rather than a REST one -- Salesforce's, for
instance -- **without a code change**.

It does not replace `routes`. Two different questions, two blocks:

| | |
| --- | --- |
| `routes` | How an agent's HTTP request becomes a typed action. Unchanged. |
| `mcp` | What the **upstream** request looks like once that action is decided: which tool, and where each argument comes from. |

Both, for a declared MCP system. That is exactly how Drive works -- a shipped
route table decides `file.read`, then a connector turns it into a
`read_file_content` call -- and the only difference here is that neither half
is Rust.

```json
"mcp": {
  "salesforce": {
    "host": "api.salesforce.com",
    "endpoint": "/platform/mcp/v1/platform/sobject-reads",
    "tools": [
      { "action": "salesforce.object.schema",
        "tool": "getObjectSchema",
        "arguments": { "sobjectType": "{sf_object}" } },
      { "action": "salesforce.record.related",
        "tool": "getRelatedRecords",
        "arguments": { "sobjectType": "{sf_object}",
                       "recordId": "{record_id}",
                       "relationshipName": "$body.relationship",
                       "apiVersion": "v62.0" } }
    ]
  }
}
```

Keyed by the system **a policy names**, not by the host. A rule saying
`resource.system == "salesforce"` keeps meaning what it meant, which is the
same promise section 9's "Two names, and why both" makes for Drive.

| Field | |
| --- | --- |
| `host` | The hostname the guard dials. A name, not a URL: no scheme, no path, no port. The port goes in `upstreams`, the path in `endpoint`. |
| `endpoint` | The MCP path on that host. Must start with `/`, and may not carry a query string -- the guard renders the request, and a value cannot become structure. |
| `tools[].action` | A declared action of **this** system. |
| `tools[].tool` | The tool's name as the server lists it. |
| `tools[].arguments` | `(argument name, where its value comes from)`. |

An argument's value is one of three things, and the vocabulary is the one
`routes` already uses:

| Written as | Comes from |
| --- | --- |
| `{sf_object}` | A scope key the action carries -- the same string the policy was asked about. |
| `$body.relationship` | A body field that route kept. Absent in the request means absent in the call, not an empty string. |
| `v62.0` | A literal, sent as written. |

### What this is an allowlist of

A tool with no entry **cannot be called**, whatever the server advertises --
the same rule, for the same reason, as section 9's "Which tools the guard can
reach". And every argument is built from the action the guard already decided
about, so nothing the agent sent can reach one the declarations did not name.
The agent's other body fields were dropped by the route before this ran.

The Salesforce example ships with `soqlQuery` deliberately left out, and it is
worth saying why, because it is the shape of the decision you will make too.
`soqlQuery` takes a whole SOQL string. If an agent supplied it, the string
would be *structure* rather than a value -- `WHERE` clauses, object names, the
lot -- and no scope key could bound it: a task scoped to one account could
read every account. So the tools worth declaring are the typed ones, whose
arguments are scope keys. Reach for `platform/sobject-reads` over
`platform/sobject-all` for the same reason: Salesforce's own read-only server
cannot write at all, so that is one fewer thing resting on your policy being
right.

### What the guard refuses at start-up

Besides the checks every declaration gets, an `mcp` block is refused if:

- `host` is a URL, or carries a path or a port.
- `endpoint` has a query string, or does not start with `/`.
- A tool names an action **of another system** -- that would make a rule
  about `resource.system` stop meaning what it says.
- An argument comes from a `{key}` the action does not carry, or from a
  `$body.field` no route for it keeps. Either would be empty at run time,
  and an empty value in somebody's API is its own kind of surprise.
- **An action of an MCP system has no tool.** This is the one that would
  otherwise look configured and not be: the action would fall through to the
  plain HTTP path and be sent as an ordinary request to an endpoint that
  speaks MCP.
- A tool names an action no route reaches, so it could never be called.

### Credentials for it

Keyed by the host the guard dials, like every other credential -- so
`GUARD_CRED_API_SALESFORCE_COM`, or a Nango connection whose key is
`api.salesforce.com`. Not `salesforce`. If you write the system name there by
mistake, `doctor` reports it as a connection nothing dials rather than letting
the guard start without a credential.

Salesforce's hosted server wants the `mcp_api` scope, which is exactly what
Nango's `salesforce-mcp` integration asks for (`default_scopes: [mcp_api,
refresh_token]`). The `refresh_token` scope is Nango's to use and not the
guard's: the guard never asks for the refresh token, as §8b describes.

**One thing to check before you rely on the read-only server.** Nango's
`salesforce-mcp` integration sends `resource=…/platform/sobject-all` in the
authorization request, which is the full-CRUD server, and names the same
endpoint as its own `mcp_endpoint`. The example above deliberately calls
`platform/sobject-reads` instead. Whether a token obtained that way is
accepted at `sobject-reads` depends on how tightly Salesforce binds the
audience of an `mcp_api` token to that `resource` value, and **we have not
tested it.** If it is refused, you have two ways out, both configuration:
point `endpoint` at `platform/sobject-all` and rely on the declared tools
being the only ones reachable, or override the integration's authorization
params in your Nango so the `resource` matches the server you mean to call.
The first is a smaller change and the second is a smaller blast radius.

### `mcp` and `tools` are different directions

Both are built, and mixing them up costs an afternoon:

| | Direction | Block |
| --- | --- | --- |
| Salesforce's hosted server, which **the guard calls** | outbound | `mcp` (this section) |
| Your own server, which **the agent calls through the guard** | inbound, over stdio | `tools` ([§9a](#mapping-your-own-servers-tools-the-tools-block)) |

### What has not been tested

The shipped Salesforce example is **untested against a live org**. The
endpoint, the tool names (`getObjectSchema`, `getRelatedRecords`,
`listRecentSobjectRecords`, `soqlQuery`, `find`) and the scope come from
Salesforce's own documentation. **The argument names are a guess.** Run
`tools/list` against your endpoint and correct them before you rely on it.
What *is* tested is the guard's half: that a declared action arrives as one
`tools/call` at the configured endpoint with the configured arguments, and
that nothing else does.

---

## 10. Read the log

**[built]**

`decisions.jsonl` is one JSON line per decision, hash-chained, appended, and
**written before the action is sent**. Refusals are recorded as well as
forwards.

```bash
interpolant report                # what the guard saw
interpolant report --json         # the same, machine-readable
interpolant-logcheck .interpolant/decisions.jsonl
interpolant-dashboard .interpolant/decisions.jsonl -o report.html
```

`logcheck` re-walks the chain with **no access to keys, credentials or
policies**, which is what makes it something an auditor can run. It prints
the chain head, so you can record a checkpoint. It fails on a log that was
edited, truncated, reordered or had a line inserted.

`dashboard` writes **one self-contained HTML file**: no server, no network,
no JavaScript, no web fonts. It can be attached to an email. If the chain
does not hold up, the page says so on its own face rather than reporting the
numbers above it as fact. The live web dashboard is **[not built]** (M6).

A line is counted once. Latency is reported as the decision time and the
whole guard overhead separately, over different numbers of requests, and
neither includes the time the outside system took.

---

### One line per decision

```bash
interpolant report --each
```

Prints the action, its scope attributes, the verdict, and **the named policy
rule that decided it**:

```
  #    action                                 verdict            why
  1    account.read account_id=ACME           forward            books-read
  3    account.read account_id=GLOBEX         deny_scope         books-read
  8    vendor.create                          hold_for_approval  books-vendors-with-approval
  12   bill.post account_id=ACME              deny_cedar         acme-bills-are-drafts-only
```

Dimmed rows are completion lines: a proxied call writes a decision line
before it goes and a completion line after, so one call is two rows.

## 11. Check the setup: `doctor`

**[built]**

```bash
interpolant doctor
interpolant doctor --no-network
interpolant doctor --no-servers
interpolant doctor --probe <ip:port>
```

Every check is phrased as *"would this work when a **client** does it"*,
not "does it work in my shell" — because a guard that runs perfectly from a
terminal can fail under a GUI client, which reports only that the
connection closed.

It checks the config, the policy bundle and its pinned digests, **every
configured MCP server, by starting it and shaking hands with it** (§9a; use
`--no-servers` to skip that), **the guard's
own start-up validation of that bundle** -- the policy against the schema, and
every declared tool mapping resolved against the routes the bundle declares --
**the attestation (exactly as the guard verifies it)**, the host key and its
file mode, the task token, the log and ledger, **the approvals door** -- that
there is one at all, where it listens, and that its token resolves and is not
written in plain text -- secret-shaped variable names in the environment
(names only), and outbound network access.

`doctor` passing and the guard starting are the same statement, and there is
a test that says so. It is one function (`guard::validate_bundle`) that both
`doctor` and the guard call, rather than two lists kept in step by hand. That
is not how it started: `doctor` used to stop at "the bundle loads", and a
`tools` mapping whose target did not resolve passed `doctor` and then stopped
the guard -- which an MCP client reports as nothing but a closed connection.
If you are reading this because that happened to you, it is fixed in 0.2.1,
and `doctor` now names the tool and the target.

Exit 0 if nothing is broken, 1 otherwise; warnings do not fail it.

---

## 12. Undo

**[built]**

```bash
interpolant undo
```

Restores the most recent backup and verifies every digest after writing.
`init` copies every file before changing it, and the copy is checked before
each write, so this is a check rather than a habit.

`.interpolant/` is kept on purpose: it holds the backups and the decision
log. Deleting the record of what an agent did, on the way out, would be the
wrong default.

---

## 13. Exit codes and failure modes

| Code | |
|---|---|
| 0 | it worked |
| 1 | it ran and the answer is no (`doctor` found something broken; `verify` found a policy that exceeds the ceiling) |
| 2 | it could not run (bad arguments, a missing file, a config that does not parse) |

**Everything fails closed.** A request with no route is denied. A policy
error is a deny. A reply whose shape a listing filter cannot read is not
relayed. A check that cannot complete is a refusal to start, never a start
without the check.

Failures you will actually meet:

| What you see | What it is |
|---|---|
| `CONNECTION_CLOSED` in your MCP client | the guard exited at start-up. Run `interpolant doctor` — the client will not show you the reason |
| `the policy attestation is for different policy bytes` | you have `require_attestation` on and edited a policy. Run `interpolant verify`, or turn the setting off |
| `reading the policy attestation ...: No such file` | as above |
| `the task token in ... is empty` | start the agent with `interpolant run`, which writes one |
| `the config says "mode": ...` or `names no "mode"` | put `"shadow"` or `"enforce"` in `guard.json` |
| `does not match its pinned digest` | a file changed and `tenants.json` still pins the old digest |
| `NotSetUp: INTERPOLANT_URL is not set` | the agent is not running behind a guard. Use `interpolant run` |
| `Denied` with a reason code | the guard refused. The code is fixed text; `interpolant report` says which rule |

---

## What is not here yet

Stated plainly so nothing is built on top of it. These are milestones M2–M8.

**The order we are doing them in**, so you can plan around it:

1. **A real connector against a real API** — Google Drive first. Everything in
   §9 is written and has only ever met a stand-in on loopback.
2. **Refresh during a task.** Obtaining, storing and refreshing tokens is
   done — a self-hosted Nango (§8b). What is left is that the guard fetches
   once at start-up, so a task outliving its token still sees a 401. The
   obstacle is the scrub set, not the fetch; §8b says why.
3. **Slack approve/deny buttons.** The approvals door is built (§9a): a page
   and a JSON endpoint a person answers a held action at, with its own
   credential. Slack would post to the same place; what is missing is request
   signature verification and a workspace to test it against.
4. **Spending and usage limits, and a kill switch** — a count per transaction
   attributed to an agent and a customer, and a stop that every running guard
   honours.
5. **The live dashboard** — today `interpolant-dashboard` writes one static
   page.

Everything else below is after those.

| | Milestone |
|---|---|
| **A real connector has never been run against a real API.** The Drive and Gmail request path is built (§9) and has only ever been exercised against stand-ins on loopback. QuickBooks Online and Slack approvals are unbuilt | M2–M4 |
| **A token is fetched once, at start-up.** OAuth sign-in, storage and refresh are a self-hosted Nango (§8b) and are built. What is not: re-fetching mid-task, so a task that outlives its access token still gets a 401 from the provider | M2 |
| **Nango's own MCP, syncs and webhooks are not used.** The guard needs Nango for auth and nothing else, which is what the free self-hosted edition provides. Its tool-calling and sync features are an Enterprise plan and the guard does not call them | — |
| `interpolant secrets move`, and a vault. Credentials are environment variables | M2 |
| Streamable HTTP MCP servers. stdio only | M2 |
| Proxied MCP results are not scrubbed | M2 |
| Slack approvals; delivering an approval at all | M4 |
| Usage and spending limits, loop detection, kill switches | M5 |
| **A guard does not act on drift.** `interpolant-toolpin --check` compares a server's current tool list against the pinned digests and is meant for CI, but no guard consults the pin when it starts or when a tool is called: a changed tool is refused only if its name is not in the mapping | M5 |
| The live web dashboard. `dashboard` writes a static page | M6 |
| Rule drafting from observed behaviour (`interpolant draft`) | M7 |
| Per-client reports, and PDF export | M7 |
| A reach scan: what an agent *could* reach versus what it used | M8 |
| `interpolant enforce` as a command; `init --coding-agent` | — |
| A signed policy bundle (org public key at a root-owned path). `require_attestation` is detection on one machine, not prevention across a fleet | — |
| A container image for cloud deployment (Modal, Azure) | — |

### Being built next, in this order

Named here rather than left out, so a plan can be made around them. None of
these is available today and none should be designed against as if it were.

| | What it will be |
|---|---|
| **Slack approve/deny buttons** | Approving without a terminal is **built** as of 0.2.3: a page and a JSON endpoint on a second listener with its own credential (§9a), keeping both guarantees — an approval is **bound to one exact action, body included**, and is **single-use**. Slack would post to that same endpoint; what is missing is verifying Slack's request signature, and a workspace to test it against |
| **An OIDC token instead of `--user`/`--role`** | `--identity-token` is refused today (§5a). Next: signature verification against the provider's JWKS, with issuer and audience pinned in configuration. Until then your backend verifies the token and passes the claims it trusts. This is a convenience, not a capability: identity already works |
| **Policies written in English** | Describe a rule, an LLM drafts Cedar, and you see **what it newly allows and newly blocks** against your own log before it applies. Cedar's validator gates it, so a draft that does not compile is never offered, and the ceiling still bounds whatever is applied. A starter template for "wide read, careful write" ships with it |
| **An optional AI check, per action** | For permissions that need judgement rather than a rule. **Off by default**, configured per action, and **it can only add a refusal, never remove one**: the deterministic decision happens first and a model is asked only about actions that already passed. Best-effort, and documented as no guarantee |
| **A dashboard with audiences** | The partner chooses by configuration what each audience sees — their own team versus their customers — which fields and actions appear and what is hidden, with defaults that hide argument values. Their team gets the full log; a customer sees only what is enabled. Today `interpolant-dashboard` writes one static page with a single global `--show-arguments` |
| **Review of policy changes an agent proposes** | An agent may propose a policy change; a review, on demand or scheduled, flags any change that **loosens or removes** a rule. `interpolant verify` already proves a workflow cannot exceed its ceiling; this is the different question of what changed between two versions |
| **Usage counting and a kill switch** | A count per transaction attributed to an agent and a customer, and a stop for one agent, one customer or everything that **every running guard honours** and that cancels pending approvals. Needs shared state |

Untested, as opposed to unbuilt: Node MCP servers via `npx`, Claude Desktop,
Cursor, servers listing ~40 tools, large tool results, and `git push` over
smart HTTP.

---

## Appendix: how it is built and checked

Operational detail. Nothing here is part of the contract, and none of it is
something to design against — it is here because integrators ask.

**What runs on every change.** A build, the full Rust and Python test suites,
every shipped example workflow checked against its tenant's ceiling, every
scope file checked against the action vocabulary, and a sandbox-config check
against a known-good and a known-bad Modal configuration. The toolchain is
pinned to exact versions and a change to the pins fails the gate.

**Formal verification.** The decision step in `guard_core` was verified with
[Verus](https://github.com/verus-lang/verus) earlier in the project; that work
was frozen on 2026-12-15, is not being extended, and is not something this
product is sold on or that you need to care about.

**What is not checked.** `cargo fmt` (the source is hand-formatted), `cargo
clippy -D warnings`, and `cargo deny`/`cargo audit` — the dependency policy was
written for a different product and the guard has never satisfied it, so adding
the job today would make CI red on arrival. No connector is exercised against a
real API anywhere in the gate; every end-to-end test runs against stand-ins on
loopback.

**Languages and dependencies.** Rust for the guard and the CLI, Python for the
SDK. The notable dependencies are
[Cedar](https://www.cedarpolicy.com/) for policy, `rustls` for TLS, and `cvc5`
for `interpolant verify` only — a guard runs with none of these installed
except what is statically linked into the shipped binaries. The wheel carries
seven programs and needs no toolchain to install.
