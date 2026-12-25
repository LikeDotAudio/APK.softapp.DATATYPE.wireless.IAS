# Operator manual: DATATYPE.wireless.IAS

## Purpose

The worker reads an IAS coordination report in HTML. It returns one record for each channel block that carries a usable frequency.

The worker has no screen of its own. It takes jobs from the message bus and answers on the message bus. The panel that shows the table is in the Data Migration tab of APK.audio.

![Output of read-only commands in this repository](../📸Shots/DATATYPE.wireless.IAS-output.png)

Figure 1. Real output of read-only commands run in this repository: the configuration, the files and the Python edge tests.

## Before you start

- You need an IAS coordination report in HTML.
- The file must be 8 MiB or smaller.
- The broker and the worker containers must run.
- Keep the report in its original HTML form. Do not convert it to a spreadsheet.

## Start the worker

1. Set the variable `APK_DEPS_TOKEN` for the image build.
2. Run `docker compose -f PODS/POD.workers/Docker/docker-compose.yml up -d --build wireless-ias` from the APK.audio root.
3. Check that the container `Worker-WIRELESS_IAS` is healthy.

The worker opens no network port. Its only door is the bus.

## Import a file in the panel

1. Open the Data Migration tab.
2. Open the frame for this format.
3. Press the button **LOOK FOR IAS FILE (.ias, .html)...**.
4. Select the file.
5. Wait for the table to fill.

The browser reads the file and sends its content as a job. The panel sends no file path. The table shows these columns: name, zone, group, device, freq_mhz, band_info.

## What the worker reads in the report

1. A paragraph that starts with `Zone:` sets the zone of the tables below it.
2. The first header cell of a table with class `Assignment` sets the group.
3. Each group of four cells is one channel. The cells are device, name, one unused cell and frequency in bold.

## Import a file from the bus

1. Subscribe to `APK.audio/System/Protocols/wireless_ias/incoming/result`.
2. Build a job with a `job_id`, a `filename` and either `text` or `content_b64`.
3. Publish the job to `APK.audio/System/Protocols/wireless_ias/outgoing/job`. Do not set the retain flag.
4. Wait for the answer with the same `job_id`.
5. Read `ok` first. When `ok` is false, read `error`.

The answer is not retained. A client that subscribes late does not get it.

## See the imported carriers

The worker keeps the carriers of each imported file until you import a file with the same name again. It also keeps them until it restarts. Each carrier appears on the bus under `APK.audio/System/Protocols/wireless_ias/Device/`. A carrier has the status `discovered`. That means that a plan names it. It does not mean that a transmitter answered.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| No answer arrives. | The worker container is not running, or the broker is down. | Start the broker and the worker. |
| The answer says the job has no job_id. | The job has no `job_id` string. | Add a `job_id`. |
| The answer says the job carries neither text nor content_b64. | The file content is missing. | Add the content. |
| The answer says the file is too large. | The file is larger than 8 MiB. | Split the file. |
| `status` is `empty`. | No row has a usable frequency. | Check the file and `skipped_rows`. |
| A second job gets a busy answer. | One job runs at a time. | Send it again later. |
| Every channel has an empty zone. | The report has no `Zone:` paragraph above the table. | Export the report again with zone headings. |

## Limits

- Usable frequencies are above 100 MHz and below 3000 MHz.
- The report has no band column. The `band_info` field stays empty.
- The worker drops a last group of fewer than four cells.
- The worker reads the HTML layout of one IAS report style.
