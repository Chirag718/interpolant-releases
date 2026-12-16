# Interpolant — releases

A permission layer for AI agents. The agent asks; the guard decides, holds
the credentials, and writes down what happened.

**This repository holds releases and documentation only. There is no source
code here.** Each release attaches one wheel per platform.

## Setting it up with a coding agent

`AGENTS.md` (or `CLAUDE.md`, the same content under the name Claude Code
looks for) is the whole setup written for an agent to follow: install, the
command sequence, how to declare your own systems, what every denial means,
and the two rules it must not break. Drop one in your project root and say:

> Read CLAUDE.md and set this project up behind Interpolant. Start in
> observe mode, run our agent once, and show me the report.

`START_HERE.md` is the same ground written for a person.

## Install

One line, for your platform. Nothing else is needed — the wheel carries the
compiled programs, and the Python package has no dependencies.

**Linux x86-64** (`manylinux_2_28`: Debian 10+, Ubuntu 18.10+, RHEL 8+, and
any current Modal image):

```bash
pip install https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-manylinux_2_28_x86_64.whl
```

**macOS arm64** (Apple silicon, macOS 11+):

```bash
pip install https://github.com/Chirag718/interpolant-releases/releases/download/v0.2.3/interpolant-0.2.3-py3-none-macosx_11_0_arm64.whl
```

Then:

```bash
interpolant --version          # interpolant 0.2.3
interpolant doctor             # checks the environment, exits non-zero if broken
```

Needs Python 3.9 or newer. There is no wheel for Windows, Linux arm64, or
Intel macOS; `pip` will say so plainly rather than fall back to a source
build.

## Start here

**[START_HERE.md](START_HERE.md)** — what it does, fifteen minutes to a real
decision, and an honest account of what is not built yet. Read this first.

**[CUSTOMER_INTERFACE.md](CUSTOMER_INTERFACE.md)** — the contract. Everything
you may rely on; anything not on that page is internal and will change
without notice.

**[MODAL.md](MODAL.md)** — running the guard beside agents on Modal.

## What is in a release

| | |
| --- | --- |
| `interpolant-0.1.0-py3-none-manylinux_2_28_x86_64.whl` | Linux x86-64. Built inside `manylinux_2_28` and then installed into a clean Debian 12 container by CI, so the glibc floor is tested rather than asserted |
| `interpolant-0.1.0-py3-none-macosx_11_0_arm64.whl` | macOS arm64, built and smoke-tested on a Mac |

Both carry the same seven programs and the same policy examples, and both are
built from the same commit. A wheel is built for one platform at a time: it
contains native binaries, and nothing cross-compiles.

```
sha256  11ad7355c50215713154c370783395b7c092024fd6fc58e08339bef7b9fdd45c
        interpolant-0.1.0-py3-none-manylinux_2_28_x86_64.whl
sha256  38d88ab918ac2bd8544ae75cae1c34c4f7801b27f323ef93076ed28ef7869993
        interpolant-0.1.0-py3-none-macosx_11_0_arm64.whl
```

## Status, honestly

The guard and its decision path are built and tested. **No connector has yet
made a call against a real API with a real credential** — the mappings are
tested against mocks shaped like the live schemas. The live dashboard,
spending limits and a kill switch are not built. `START_HERE.md` has the full
account, and nothing on these pages is aspirational: a section describing
something unbuilt says so in its first line.

## Licence

Proprietary, and **evaluation only**. [LICENSE](LICENSE) lets you install it,
run it against your own non-production systems, and demonstrate it inside your
own organisation. It does not let you run it in production or use it
commercially, and it does not let you redistribute it — for any of those, get
in touch and we will put an agreement in place.
