# inventum-cli (public releases)

Public binary distribution of **inventum-cli** (`inventum` command) — the company AI
environment setup tool (OpenCode on the Inventum model path).

The source lives in the private `inventum-platform` repository (`cli/` subdirectory).
This repo exists only so anyone can install the published wheel **without access to
that private repository** and without GitHub authentication.

## Install

```sh
uv tool install --from https://github.com/inventum-solutions-vietnam/inventum-cli-releases/releases/download/v0.1.0/inventum_cli-0.1.0-py3-none-any.whl inventum-cli
```

Swap `v0.1.0` for the latest release tag. Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/).
After installing, `inventum setup` and `inventum login` configure OpenCode; `inventum doctor` verifies it.

No `gh` login, no repository access, and no private-repo clone are needed for the install itself.
`inventum setup` still needs Cloudflare Access sign-in and OpenCode 2.3.0+ — see the
private `cli/README.md` for the full workflow.

## Versioning

Same versioning as the private source: each `v*` tag on the private repo publishes a
matching wheel here as a GitHub Release asset. The wheel is the single source of truth
for installs; do not install from source unless you are a repo member.
