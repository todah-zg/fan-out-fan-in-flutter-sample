# Fan-out / fan-in sample: sharded Flutter tests

A Melos workspace whose tests run on several Codemagic machines at once. The
coordinator workflow starts shard builds through the Codemagic REST API, runs
one shard itself, waits for the rest and publishes one merged JUnit report.

Companion to the Codemagic docs page on fan-out / fan-in builds.

## Layout

| Path | What it is |
|---|---|
| `packages/*` | Four Flutter packages with tests, plus `test_support` |
| `codemagic.yaml` | Single-machine, sharded and duration-split workflows |
| `ci/fan_out.py` | Coordinator: starts child builds, waits, merges JUnit |
| `ci/shard_tests.py` | Assigns test files to shards (by count or by duration) |
| `ci/test_package.sh` | Runs one package's share of the tests (`melos run test:shard`) |
| `ci/checkout_commit.sh` | Makes a shard test the coordinator's commit |

## Setup

1. Add the repository to Codemagic.
2. Create a variable group named `codemagic_api` with a secret variable
   `CODEMAGIC_API_TOKEN` holding a Codemagic API token.
3. Start the `flutter-tests` workflow, or push a commit.

## Simulated test time

Each test file calls `simulateWork(units)`, a CPU-bound loop, so the suite
behaves like a slow real-world suite: test files that run at the same time
compete for cores, and the effect of sharding shows up in build durations. Two
environment variables exist only to exercise failure handling:

- `FAIL_ONE_TEST=true` makes one test in `validators` fail.
- `HANG_SHARD=<n>` makes shard `n` hang, to test the coordinator's timeout.

To pass them from the coordinator to every shard, also set
`FAN_OUT_FORWARD_VARS=FAIL_ONE_TEST,HANG_SHARD`.

<!-- Branch used to check which status checks a pull request gets. Safe to delete. -->
