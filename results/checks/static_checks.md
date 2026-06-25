# CI Static Check Results

Run: `for check in ci_checks/check-*.sh; do bash "$check" tasks/ldpc-bp-decoder; done`

| Check | Result |
|-------|--------|
| check-allow-internet.sh | PASS |
| check-canary.sh | PASS |
| check-dockerfile-platform.sh | PASS |
| check-dockerfile-references.sh | PASS |
| check-dockerfile-sanity.sh | PASS |
| check-gpu-types.sh | PASS |
| check-instruction-suffix.sh | PASS |
| check-nproc.sh | PASS |
| check-pip-pinning.sh | PASS |
| check-separate-verifier.sh | PASS |
| check-task-absolute-path.sh | PASS |
| check-task-fields.sh | PASS |
| check-task-slug.sh | PASS |
| check-task-timeout.sh | PASS |
| check-test-file-references.sh | PASS |
| check-test-sh-sanity.sh | PASS |
| check-trial-network-fetch.sh | PASS |
