# Changelog

All notable changes to [anacrolix/dht](https://github.com/anacrolix/dht) are documented in this file.

## [v2.25.0] - 2026-12-02

Fixes a remotely triggerable crash and several correctness bugs, requires Go 1.26, and drops a
number of dependencies (anacrolix/stm, multiless, bradfitz/iter, docopt-go, golang.org/x/exp and
the direct missinggo ones).

**Security:**

- `announce_peer`, `put` and `get` queries without an arguments dict no longer crash the server;
  any remote packet could trigger this. They now get a protocol error, as `get_peers` and
  `find_node` already did (#86, `a9c967f`). Thanks to @ShivamB25

**Behaviour changes:**

- Requires Go 1.26 (#86, `a9c967f`)
- `BootstrapContext` always waits for its traversal to stop, and returns the traversal's stats
  along with any context error, instead of returning while queries were still outstanding (#86,
  `a9c967f`)

Changes:

- `find_node` and `get` replies return the nodes closest to the queried target, not to an unset
  info hash (#86, `a9c967f`)
- `Server.Put` honours its `QueryRateLimiting` argument, and `getput.Get`/`Put` no longer
  dereference a nil `seq` in unsigned responses or leak a traversal when starting nodes can't be
  found; neither do `Bootstrap` and `AnnounceTraversal` (#86, `a9c967f`)
- Traversal stats are read without data races: add `traversal.Operation.LoadStats`, used by the
  announce, bootstrap and get/put snapshots (#86, `a9c967f`)
- Fix a panic marshalling non-empty `CompactInfohashes`, the BEP 51 samples response (`e789889`)
- Fix in-memory peer store address retrieval, and allocate less when retrieving peers (`3138f98`,
  `23d34d8`)
- `krpc.Error` decoding no longer relies on `recover`, and `NodeInfo` decoding checks its input
  length (#86, `a9c967f`)
- Drop anacrolix/stm and the direct missinggo dependencies (`77a53a3`), and use the standard library
  in place of multiless, bradfitz/iter, docopt-go and x/exp (#86, `a9c967f`)
- Tests use go-quicktest/qt (`a669bdd`)
