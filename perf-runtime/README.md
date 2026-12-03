# Runtime for the push-down load tests

The packages under `bala/` are built from the pull requests of ballerina-library#9948:

- `ballerinax/persist.sql` 1.9.0 from module-ballerinax-persist.sql#140 (bec359b)
- `ballerina/dataservice` 0.1.1 from module-ballerina-dataservice#7 (03f1270)

The `Perf runtime` workflow adds them to the runtime artifact of `main` and uploads the result, which the load-test
workflow takes as its distribution. The `ds_http_*_pushdown` tests are generated with the persist tool of
persist-tools#470 (b53a9b9d). The `ds_http_*_core` tests keep the released packages through their `Dependencies.toml`.

`ballerinax/persist.sql` 1.9.1 and 1.9.2 are two forms of the batch read of to-many relations (ballerina-library#9375),
built on 1.9.0: 1.9.1 reads the related records with `OR` and a `CASE` column, 1.9.2 with `IN`. The `ds_client_*_tm_*`
tests compare them: `_tm_base` keeps 1.9.0, `_tm_case` 1.9.1 and `_tm_in` 1.9.2 through their `Dependencies.toml`.

`ballerinax/persist.sql` 1.8.1 is the `main` branch of the module (284bc91) and 1.8.2 is `main` with the batch read of
to-many relations alone. The `ds_client_*_tm_main` and `ds_client_*_tm_fix` tests compare them through their
`Dependencies.toml`.
