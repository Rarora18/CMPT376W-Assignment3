# Install and run LogLens

LogLens is a command-line Python script that counts records in a CSV log file. It reads a file on your computer and prints a count. It does not change the file, upload it, or diagnose the events in the log.

These steps are for undergraduate computing students and new technical interns who have used a terminal and a CSV file, and who are running LogLens for the first time. The shorter [project overview](../README.md) uses the same commands, column names, and level values as this page.

Downloading the repository needs a network connection. The count itself does not. LogLens does not send the CSV anywhere.

## Before you start

You need:

- Python 3.10 or newer.
- Git, if you plan to clone the repository. The ZIP method does not need it.
- This repository on your computer.
- A CSV file whose header contains `timestamp`, `level`, and `message`.

LogLens uses only the Python standard library, so there is no package to install.

## 1. Get the repository

Use either method. When you finish, the terminal's current directory must be the repository root: the folder that contains `loglens.py`, `data`, and `docs`.

### Clone with Git

```bash
git clone https://github.com/Rarora18/CMPT376W-Assignment3.git
cd CMPT376W-Assignment3
```

### Download a ZIP file

1. Open [the LogLens repository on GitHub](https://github.com/Rarora18/CMPT376W-Assignment3).
2. Select **Code**, then **Download ZIP**.
3. Extract the archive.
4. Open a terminal and change to the extracted folder. The folder contains `loglens.py`.

A ZIP download may add `-main` to the folder name. Use the folder that contains `loglens.py`, whatever the folder is called.

## 2. Check Python

```bash
python --version
```

You need Python 3.10 or a newer 3.x release. If the shell cannot find `python`, try:

```bash
python3 --version
```

```bash
py --version
```

Use whichever command reports Python 3.10 or newer. The examples use `python`; replace it with your command if it differs.

## 3. Run the sample

The sample file `data/sample_logs.csv` has six records: two `INFO`, two `WARN`, and two `ERROR`.

Count the `ERROR` records:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

Count every record:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

Show the options the script accepts:

```bash
python loglens.py --help
```

## 4. Count records in your own file

```bash
python loglens.py --file path/to/your-log.csv --level ERROR
```

- Replace `path/to/your-log.csv` with the path to your CSV. The path may be relative to the repository root, or it may be a full path.
- `--file` is required.
- `--level` is optional. The only accepted values are `INFO`, `WARN`, and `ERROR`. Omit `--level` to count every record.
- Type the level in uppercase. The value `error` is rejected.

The header must include `timestamp`, `level`, and `message`. LogLens does not accept `date`, `severity`, or `details` in place of those names. It prints one line and leaves the CSV unchanged.

## 5. Fix common problems

When LogLens rejects a command, it prints a usage line first. The error is on the line after it. Match that error to one case below.

### The shell cannot find `python`

Try `python3` or `py`, as described in [Check Python](#2-check-python).

### `error: File not found:`

The path after `--file` does not name a file LogLens can open. Check the spelling, confirm that the terminal is in the repository root, and try the sample path `data/sample_logs.csv`. Reinstalling Python does not create the missing file.

### `error: Cannot read file:`

The file exists, but this account is not allowed to read it. Choose a file you are allowed to open.

### `error: the following arguments are required: --file`

The command named a CSV without `--file`. Put `--file` before the path:

```bash
python loglens.py --file data/sample_logs.csv
```

### `error: CSV must contain timestamp, level, and message columns`

The header does not include those three names. Rename the header cells to `timestamp`, `level`, and `message`. LogLens will not repair the file.

### `invalid choice` for `--level`

Use `INFO`, `WARN`, or `ERROR`. Lowercase values and other words are rejected. Omit `--level` to count all records.

## Ask for help

If those checks do not fix the run, report the problem with three items:

- the command you ran, with any private part of a path removed
- the exact error text
- a few rows you composed that use the same header and level values

Do not attach an original log to a public issue or any other public post. A log from a work or personal system can contain private information. A description and a sanitized example are enough.
