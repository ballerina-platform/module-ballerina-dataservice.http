# Runtime for the push-down load tests

The packages under `bala/` are built from the pull requests of ballerina-library#9948:

- `ballerinax/persist.sql` 1.9.0 from module-ballerinax-persist.sql#140 (bec359b)
- `ballerina/dataservice` 0.1.1 from module-ballerina-dataservice#7 (03f1270)

The `Perf runtime` workflow adds them to the runtime artifact of `main` and uploads the result, which the load-test
workflow takes as its distribution. The `ds_http_*_pushdown` tests are generated with the persist tool of
persist-tools#470 (b53a9b9d). The `ds_http_*_core` tests keep the released packages through their `Dependencies.toml`.
