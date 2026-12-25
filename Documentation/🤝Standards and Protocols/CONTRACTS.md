# Contracts: DATATYPE.wireless.IAS

Each line gives the code that keeps the contract. Paths are relative to this repository.

## MQTT topics

| Topic | Direction | Retained | Payload | Kept by |
|---|---|---|---|---|
| `APK.audio/System/Protocols/wireless_ias/outgoing/job` | subscribe | no | `{job_id, filename?, text? \| content_b64?}` | `SRC/src/lib.rs:6` |
| `APK.audio/System/Protocols/wireless_ias/incoming/result` | publish | no | `{schema:1, job_id, tool, ok, result, error, elapsed_ms}` | `SRC/src/lib.rs:7` |
| `APK.audio/System/Protocols/wireless_ias/incoming/api` | publish | yes | the worker's self description, written by `apk-plugin-runner` | `SRC/src/lib.rs:99` |
| `APK.audio/System/Protocols/wireless_ias/Device/{key}/{leaf}` | publish | no | one topic per leaf, restated every `restate_s` | `SRC/src/carriers.rs:7` |
| `APK.audio/Discovery/wireless_ias/{deviceId}` | publish | per runner | DiscoveryPresence, status `discovered` | `SRC/src/carriers.rs:8` |

The `text` field wins over `content_b64`. A job over `max_job_bytes`, or without a `job_id`, is answered with `ok: false`. The job reader is `read_file_job` in the wireless kernel (DATATYPE.wireless.CSV, `SRC/kernel/src/job.rs`). `tool` is `DATATYPE.wireless.IAS` (`SRC/src/lib.rs:34`).

## Result document

`result` is `{status, source_format: "IAS_HTML_Report", file_path, total_channels, skipped_rows, channels[]}`. Each entry is `{zone, group, device, name, freq_mhz, band_info}`. The shape is pinned by the test `the_result_shape_is_pinned` (`SRC/src/lib.rs:205`).

## Carrier leaves and identity

Leaves: `name`, `device_class` (`Wireless Transmitter`), `frequency_mhz`, `channel`, `band`, `model`, `manufacturer`, `device`, `zone`, `group`, `source_file` (`SRC/src/carriers.rs:51`). A value the file does not carry is `-`. An empty `band` takes the ITU band of the frequency (`SRC/src/carriers.rs:141`).

`deviceId` is `wireless_ias:plan:{fnv1a64(unit)}` (`SRC/src/carriers.rs:23`). The unit for this format is: file, zone, group, device, channel name (`SRC/src/lib.rs:62`). An address is never an identity.

## Configuration, `SRC/config.ini` section `[wireless_ias]`

| Key | Value shipped | Read by |
|---|---|---|
| `raise`, `enabled` | `compose`, `true` | `apk-plugin-runner` |
| `max_job_bytes` | 8388608 | `SRC/src/lib.rs:43` |
| `restate_s` | 30 | `SRC/src/carriers.rs:224` |
| `presence_protocols`, `presence_inactive_after_s` | `wireless_ias`, 90 | runner presence tracker |

The file is compiled into the binary (`SRC/src/lib.rs:37`).

## Environment variables

| Variable | Default | Meaning | Kept by |
|---|---|---|---|
| `MQTT_HOST`, `MQTT_PORT` | `broker`, `1883` (from `APK_WORKER_MQTT_HOST`/`PORT`) | broker address | `Docker/docker-compose.yml:46` |
| `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | empty | broker sign-in | `Docker/docker-compose.yml:48` |
| `APK_NODE`, `APK_IMAGE_REV`, `APK_POD` | empty, `unstamped`, `POD.workers` | reported in `incoming/api` | `Docker/docker-compose.yml:55` |
| `APK_TELEMETRY_PORT` | 8225 | telemetry port; 0 turns it off | `SRC/agent.toml:20` |

## HTTP and container

| Item | Value | Kept by |
|---|---|---|
| `GET /status`, `GET /telemetry` | 127.0.0.1:8225 inside the container; not published | `SRC/agent.toml:21` |
| Health check | `apk-plugin-health` | `Docker/docker-compose.yml:60` |
| Container | `Worker-WIRELESS_IAS`, project `workers`, read-only root, all capabilities dropped | `Docker/docker-compose.yml:28` |

## Input format

| Element | Meaning | Kept by |
|---|---|---|
| `<p>Zone: X</p>` | zone of the tables that follow, in document order | `SRC/importer/src/lib.rs:55` |
| `table.Assignment`, first `<th>` | group | `SRC/importer/src/lib.rs:88` |
| 4 `<td>` | device, name, unused, frequency inside `<b>` | `SRC/importer/src/lib.rs:93` |

## Library contracts

| Item | What it is | Where |
|---|---|---|
| `IasChannel`, `IasParseResult` | the parser types | `SRC/importer/src/lib.rs:15` |
| `apkaudio-wireless-kernel` | frequency rule, status word, job envelope; taken by git revision from DATATYPE.wireless.CSV | `SRC/Cargo.toml:9` |
| `IMPORT.file.HTML/Entry.py` | `convert_ias_html_to_markers(html)` over `oaRustCore.html_scraper`; status `live` or `unavailable` | `IMPORT.file.HTML/Entry.py:43` |

## Outside standards and shared contracts

- MQTT, through the shared runner `apk-plugin-runner` and `apkaudio-contracts`, tag `sdk-v2.5` (`SRC/Cargo.toml:36`).
- MHz frequencies; ITU band names VHF and UHF for the carrier `band` leaf.

## Additions: test override and softapp declaration

| Contract | Detail | Kept at |
|---|---|---|
| `APK_WIRELESS_IMPORT_DIR` | tests of `IMPORT.file.HTML` only: the folder that holds the importer under test | `IMPORT.file.HTML/Tests/conftest.py:20` |
| `display.json` | softapp declaration: `name`, `category` `DATATYPE`, `entry`, `tech`, `requires` (plugin `wireless_ias`, service `broker`) | `display.json` |

## Self-test, build and dependency contracts

| Item | Contract | Kept by |
|---|---|---|
| `APK.audio/System/Protocols/wireless_ias/outgoing/selftest_run` | the runner answers it with the report of `self_test(depth)`. Checks, all of depth `Own`: `landing_spots_build`, `config_section_still_names_this_module`, `a_job_round_trips_through_the_parser` (an IAS report; expects 2 channels and 1 skipped block) | `SRC/src/self_test.rs` |
| Job packet limit | MQTT maximum packet = `max_job_bytes / 3 * 4 + 64 KiB` | `SRC/src/lib.rs`, `run_job_agent` |
| Health check timing | every 60 s (start 5 s, start period 20 s), timeout 5 s, 3 retries | `Docker/docker-compose.yml` |
| Networks | `default` = `workers`; `bus` = external `apk-audio_default` | `Docker/docker-compose.yml` |
| Image | `worker-wireless-ias:local`; user `worker`, uid 10001 | `Docker/Dockerfile` |
| `APK_DEPS_TOKEN` | BuildKit secret `apk_deps_token`, used to fetch the pinned sibling repositories; never a build argument. Not used at run time | `Docker/docker-compose.yml:81`, `Docker/Dockerfile` |
| Pinned git sources | `apkaudio-wireless-kernel` at rev `235ab6df` of DATATYPE.wireless.CSV | `SRC/Cargo.toml`, `SRC/importer/Cargo.toml` |
| `IMPORT.file.HTML/requirements.txt` | pins `apk-wireless-import` at a DATATYPE.wireless.CSV rev; `oaRustCore` is optional | `IMPORT.file.HTML/requirements.txt` |

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/System/Protocols/wireless_test/Device/wireless_test_plan_` | `SRC/src/carriers.rs:257` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |
| `APK.audio/System/Protocols/wireless_ias/Device/wireless_ias_plan_` | `SRC/src/lib.rs:234` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |

## Audit coverage

Audit of 2026-12-24.

Read: `SRC/src/lib.rs` (code), `SRC/src/carriers.rs` (read once; the file is byte-identical in the five wireless repositories), `SRC/src/bin/apk-plugin-health.rs` (identical), `SRC/src/bin/apk-worker-*.rs`, `SRC/agent.toml`, `SRC/config.ini`, `SRC/check.sh`, `display.json`, `Docker/docker-compose.yml`, `Docker/Dockerfile`, `SRC/Cargo.toml`, `SRC/importer/src/lib.rs`, `SRC/src/self_test.rs`, `SRC/importer/Cargo.toml`, `SRC/importer/tests/fixtures.rs`, `IMPORT.file.HTML/` (`Entry.py`, `requirements.txt`, `Tests/*.py`), `.gitignore`, `README.md`, the head of `test_data/report.html`.

Not read: `SRC/Cargo.lock`, the rest of `test_data/report.html`, the kernel sources (they are in DATATYPE.wireless.CSV and were read there).
