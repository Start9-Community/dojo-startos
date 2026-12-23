# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **Upstream is a git submodule** — `git submodule update --init` before building. The Dockerfile builds from it plus Tor and Soroban from source, so a cold image build is slow.
- **The four daemons must keep sharing one `SubContainer` instance.** MariaDB, Soroban, the API under pm2, and nginx talk to each other over `127.0.0.1`; splitting them breaks every internal connection.
- **Pass settings to Dojo as `S9_*` variables, never under upstream's names.** `assets/config.env` sources upstream's `docker/my-dojo/.env` first and then maps `S9_*` onto `NODE_API_KEY`, `BITCOIND_IP` and the rest, so an upstream name set from `main.ts` is clobbered.
