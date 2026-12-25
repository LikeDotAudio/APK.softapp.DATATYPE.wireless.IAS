# Development ideas: DATATYPE.wireless.IAS

Directions that the code and its history show. Planned work lives in the APK.audio roadmap, not here.

## Document order is the data model
An IAS report carries meaning in position: a heading governs what follows. The single walk over `p` and `table.Assignment` keeps that meaning (`SRC/importer/src/lib.rs:64`). A richer report would add selectors to the same walk.

## One Rust parser, two consumers
The crate `apkaudio-wireless-ias` is linked by path by the worker and by git revision by the data migration manager (`SRC/Cargo.toml:6`). The Python edge is a separate scraper path over `oaRustCore`. It declares its status instead of pretending to parse (`IMPORT.file.HTML/Entry.py:40`).

## A worker is a job, not a service
The worker holds no file and serves no path. A caller sends bytes and gets a document (`SRC/src/lib.rs:48`). The same parser therefore runs from a panel, a script or a test. The runner supplies session, resubscribe, busy answer and self test (ROAD-3472 is cited at `SRC/src/lib.rs:102`).

## A plan becomes presence
An imported file is turned into carriers on the same tree that radios use (ROAD-3519, `SRC/src/carriers.rs:4`). A reader that knows one radio then knows a planned one. The status stays `discovered`, so a plan never looks like a unit that answered.
