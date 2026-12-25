# Character: DATATYPE.wireless.IAS

The code is small and careful. It would rather say nothing than say something the file did not say.

## It reads a document in order
The parser walks headings and tables in one pass. The comment records the failure that made it so: "all 168 channels of `test_data/report.html` came out \"Zone 6\"" (`SRC/importer/src/lib.rs:59`). Reading every heading first gave every channel the last zone.

## A placeholder is a lie
"A cell the report leaves empty stays empty" (`SRC/importer/src/lib.rs:61`). The same comment explains that a label such as "UHF" reads downstream as something the report said.

## Tests do not touch the live bus
The parser does not publish, "so a test run never overwrites live retained state" (`SRC/importer/src/lib.rs:7`).

## The family voice
The carrier code is the same in all five wireless workers. It says "THE SAME PATH PLUGIN.WIFI TAKES." (`SRC/src/carriers.rs:11`) A file import and a live radio scan speak one tree. It also says "Nothing here is guessed" (`SRC/src/carriers.rs:65`).
