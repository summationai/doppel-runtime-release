# Security

## Reporting a vulnerability

Please email **rc@summation.com**. Don't open a public issue for a security problem.

Include what you found, how to reproduce it, and the version (`doppel-runtime version`). We'll reply to confirm we've
received it and keep you posted while we fix it.

## Scope

- The `doppel-runtime` command and `install.sh` published here
- The runner and sandbox images a release names (`release.json`)
- How a runner keeps its members' sign-ins and the tokens Doppelwerk hands it

## Supported versions

Only the latest release gets fixes. `doppel-runtime update` installs it.

## Checking a download

Every release lists the SHA-256 of each file in `SHA256SUMS`; `install.sh` and `doppel-runtime update` refuse a file
that doesn't match.
