# Changelog

## Unreleased

- The peering settings of core 0.8 as options (UN-RFC 0039, unseenet/unseenet#230):
  `peering` (`auto` or `off`; `ask` needs a way to approve, which comes with the node's
  operator channel), `max_auto_peers`, `peer_after_days`, `peer_quiet_days` and
  `peer_remove_days`; and `spread` and `welcome_new` from core 0.7.1. A node image before
  0.8 leaves the 0.8 ones out.

## 0.1.0

- First version, on `ghcr.io/unseenet/node:0.7.0`.
- Every setting of `node.toml` is an option: the everyday ones shown, the rest
  under "Show unused optional configuration options".
- The node peers by itself (`auto_peers`); particular peers, what the node
  carries and spam reports are set in the Configuration tab.
