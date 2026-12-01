# doppel-runtime

Releases of `doppel-runtime`, the review runner for [Doppelwerk](https://doppelwerk.ac0.app). Doppelwerk decides which
pull requests get reviewed and posts the reviews; a runner, on a machine your organization controls, runs each review
in a sandbox and sends back the verdict.

This repository holds the released binaries and the install script only. The source isn't public.

## Requirements

- A Mac (Apple silicon or Intel) or Linux (arm64 or x86_64)
- Docker 26 or later

## Install

```sh
brew install summationai/tap/doppel-runtime          # Mac
curl -fsSL https://github.com/summationai/doppel-runtime-release/releases/latest/download/install.sh | sh   # Linux, or a Mac without Homebrew
```

`install.sh` checks the download against the release's `SHA256SUMS`. `DOPPEL_RUNTIME_VERSION=X.Y.Z` installs a
specific release.

## Pair a runner

In Doppelwerk, open **Runners → Add a runner** for the code, then:

```sh
doppel-runtime pair <code> --bff https://doppelwerk.ac0.app
```

Each member who should pay for reviews on this runner adds a seat (**Settings → Runners → Add my seat**) and approves
the model sign-in in their own browser:

```sh
doppel-runtime seat add <seat code>
doppel-runtime status     # the workspace, and each seat's state
```

A runner is meant for use inside your own organization, with each member signing in to their own account. Sign-ins
stay on the runner.

## Update

```sh
doppel-runtime update
```

If `install.sh` put the command in `/usr/local/bin`, run `sudo doppel-runtime update`. Homebrew installs update with
`brew upgrade doppel-runtime`.

## Security

Please report vulnerabilities privately: see [SECURITY.md](SECURITY.md).

## License

See [LICENSE](LICENSE).
