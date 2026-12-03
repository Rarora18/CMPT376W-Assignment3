# LogLens

LogLens is a command-line Python script that counts records in a CSV log file. It can count every record, or only the records at one log level. It reads the file on your computer. It does not change the file, upload it, or store it anywhere else, and it does not diagnose the events the log describes.

This guide is for undergraduate computing students and new technical interns who have used a terminal and a CSV file, and who have not used LogLens before. Download steps, the Python check, and common errors are in the [installation guide](docs/INSTALL.md).

## Requirements

- Python 3.10 or newer. LogLens uses the Python standard library only. You do not need `pip` or a third-party package.
- A CSV file whose header contains `timestamp`, `level`, and `message`.
- Uppercase level values when you filter: `INFO`, `WARN`, or `ERROR`.

The examples below use `python`. If that command is missing, use `python3` or `py` instead.

## Get the project

1. Clone this repository, or download it as a ZIP file. Both procedures are in the installation guide under [Get the repository](docs/INSTALL.md#1-get-the-repository).
2. Open a terminal in the repository root. That folder contains `loglens.py`.
3. Run every command in this guide from the repository root.

## Run LogLens

Count the `ERROR` records in the included sample:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

Count every record by omitting `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

List the accepted options:

```bash
python loglens.py --help
```

## Command reference

| Argument | Required | Purpose |
| --- | --- | --- |
| `--file` | Yes | Path to the CSV log file. |
| `--level` | No | Count only `INFO`, `WARN`, or `ERROR`. Omit it to count all records. |
| `--help` | No | Print the valid command-line options. |

To count a different file, keep `--file` and replace `data/sample_logs.csv` with that file's path.

## Input file

The header row must contain these names, spelled exactly as shown:

- `timestamp`
- `level`
- `message`

The sample file is [data/sample_logs.csv](data/sample_logs.csv). It contains six records: two `INFO`, two `WARN`, and two `ERROR`. Other columns may be present. LogLens still requires the three names above. It does not rename columns or correct level values.

## How to read the result

LogLens prints one line. The word after `matching` is the level you requested, or `ALL` when you omit `--level`. The final number is how many records matched. On the sample file, `--level ERROR` prints `Records matching ERROR: 2`. A command with no `--level` prints `Records matching ALL: 6`.

That line is a count. It is not an explanation of a failure in the system that produced the log.

## If you need help

Start with the [installation guide](docs/INSTALL.md) when a command fails.

If you ask for help in a public place, include the command you ran, the exact text LogLens printed, and a short example you wrote yourself. Do not post a private or sensitive log. Remove names, account details, and other confidential text from any sample you share.
