# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The charm and the bitcoin-rpc-proxy are released together under a single
version. Each release lists changes per vertical (`Charm` / `Proxy`); a
vertical with no changes states `No changes this release.`

## [Unreleased]

### Charm

- The event log records the Juju task ID of each action, so the user who ran it can be found in the controller's audit log.
- The charm can be deployed on Ubuntu 26.04.

### Proxy

- No changes this release.

## [0.4.1] - 2026-11-13

### Charm

- No changes this release.

### Proxy

- Idle keep-alive timeout raised from 60s to 120s so it outlasts the Iris
  gateway's 90s backend connection pool. Iris was reusing connections the
  proxy had already closed and returning HTTP 500 (`EOF`) on roughly 1 to 2%
  of requests, which held api-bitcoin-mainnet at ~97.5% on the status page.

## [0.4.0] - 2026-07-06

### Charm

- Event log entries now carry context: `config-changed` records which tracked
  config keys changed and their new values (`rpc-password` redacted), and
  `upgrade-charm` records the target charm version. `get-node-info` truncates
  each entry's detail for its compact view; `print-event-log` keeps it in full.

### Proxy

- No changes this release.

## [0.3.0] - 2026-07-06

### Charm

- Added a rolling, timestamped event log: the charm records every lifecycle
  hook (`install`, `config-changed`, `upgrade-charm`, `start`, `stop`) and
  every action it runs (`update-status` excluded). `get-node-info` now reports
  the latest 16 entries, and a new `print-event-log` action dumps the full
  history (up to the most recent 256 entries).
- Various smaller cleanup items.

### Proxy

- Various smaller cleanup items.

## [0.2.1] - 2026-06-09

### Charm

- Fixed `upgrade-charm`/`config-changed` failing with `OSError: [Errno 26]
  Text file busy` when re-installing the proxy binary. `install_rpc_proxy` now
  downloads to a temp file and atomically `os.replace`s it over
  `/home/bitcoin/bitcoin-rpc-proxy`, so the write no longer collides with the
  running `bitcoin-rpc-proxy` service (`ETXTBSY`).

### Proxy

- No changes this release.

## [0.2.0] - 2026-06-09

### Charm

- The `upgrade-charm` hook no longer restarts a running bitcoind on a no-op
  charm upgrade. It now restarts the node only when something bitcoind actually
  consumes changed -- its systemd unit or its rendered `/etc/default/bitcoind`
  args -- so a pure harness/charm-code refresh leaves a synced node's RPC
  undisturbed. `install_service_file` and `update_service_args` now report
  whether they changed anything to drive this decision.
- Fixed install hook failing on Ubuntu 24.04 with PEP 668
  `externally-managed-environment`: the monitor's pip dependencies
  (`prometheus_client`, `python-bitcoinlib`, `riprova`) now install into a
  dedicated, version-pinned venv instead of the system Python, and the
  `bitcoind-monitor` service runs from that venv.

### Proxy

- The proxy now authenticates to bitcoind on behalf of callers that send no
  `Authorization` header, injecting the configured upstream credentials
  (`PROXY_UPSTREAM_USER`/`PROXY_UPSTREAM_PASSWORD`) on the forward path. This
  lets an unauthenticated front end (e.g. HAProxy) reach bitcoind with the
  method allowlist as the sole policy gate. A caller-supplied `Authorization`
  still takes precedence. The main port (`:8331`) must therefore be
  network-restricted to the trusted front end.

## [0.1.0] - 2026-06-05

### Charm

- Initial release: a Juju machine charm that installs and operates a Bitcoin
  Core full node as the `bitcoind` systemd service on Ubuntu 24.04, with a
  `bitcoind-monitor` Prometheus exporter, node lifecycle actions
  (`start-node`, `stop-node`, `restart-node`, `get-node-info`), and
  configuration for client version, RPC credentials, and service arguments.

### Proxy

- Initial release: `bitcoin-rpc-proxy`, a filtering reverse proxy that is the
  node's only RPC front door (bitcoind stays loopback-only), with a method
  allowlist, configurable listen address, and an admin endpoint exposing
  health and Prometheus metrics.

[Unreleased]: https://github.com/dwellir-public/bitcoin-rpc-operator/compare/v0.4.1...HEAD
[0.4.1]: https://github.com/dwellir-public/bitcoin-rpc-operator/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/dwellir-public/bitcoin-rpc-operator/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/dwellir-public/bitcoin-rpc-operator/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/dwellir-public/bitcoin-rpc-operator/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/dwellir-public/bitcoin-rpc-operator/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/dwellir-public/bitcoin-rpc-operator/releases/tag/v0.1.0
