# FRITZ!SYNC

**A lightweight Windows Batch utility for synchronizing FRITZ!NAS drives with local backup destinations.**

FRITZ!SYNC is a Windows Batch application built around Microsoft's `ROBOCOPY` utility. It synchronizes the contents of drives connected to a FRITZ!Box with one or more local storage devices.

The software is designed to automate repetitive synchronization tasks, maintain multiple copies of your data and make it easier to schedule backups.

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

---

## Table of Contents

- [Overview](#overview)
- [Main Features](#main-features)
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Command-Line Usage](#command-line-usage)
- [Command-Line Parameters](#command-line-parameters)
- [Simulation Mode](#simulation-mode)
- [Automatic Shutdown](#automatic-shutdown)
- [Multiple Backup Destinations](#multiple-backup-destinations)
- [Scheduled Synchronization](#scheduled-synchronization)
- [Log Files](#log-files)
- [Destination Drive Protection](#destination-drive-protection)
- [Verifying Your Backup](#verifying-your-backup)
- [Troubleshooting](#troubleshooting)
- [Technical Details](#technical-details)
- [Project Information](#project-information)

---

## Overview

A NAS device should not be considered a backup by itself. Even when it uses a RAID configuration, hardware failure, accidental deletion or other problems can still result in data loss.

FRITZ!SYNC helps you create additional copies of the data stored on your FRITZ!NAS.

The application uses `ROBOCOPY`, a command-line file-copying utility included with Microsoft Windows, to synchronize source and destination directories.

Its main purpose is to create an accurate copy of a FRITZ!NAS drive on one or more separate storage devices.

## Main Features

- Synchronization of FRITZ!NAS drives with local storage devices.
- Support for up to ten configured destinations.
- Incremental synchronization: only detected differences are processed.
- Mirroring of source and destination contents.
- Simulation mode to inspect planned changes before applying them.
- Automatic computer shutdown after synchronization.
- Command-line operation.
- Support for Windows Batch scripts and scheduled tasks.
- Separate log files for synchronization sessions.
- Destination drive identification and validation.

## How It Works

FRITZ!SYNC uses the `ROBOCOPY` mirroring functionality to keep the destination aligned with the source.

The first synchronization may take a considerable amount of time, depending on the amount of data and the performance of the network and storage devices.

Subsequent runs process only the differences detected by `ROBOCOPY`.

### Mirroring behaviour

| Source changes | Destination behaviour |
|---|---|
| A new file is added | The file is copied |
| An existing file is modified | The destination file is updated |
| A file is deleted | The destination file is deleted |
| A file is missing from the destination | The file is copied again |
| A destination file differs from the source | The source version replaces it |

**Important:** FRITZ!SYNC performs synchronization, not versioned backup. Since mirroring also propagates deletions, a file deleted from the source can also disappear from the destination.

For this reason, using multiple backup drives and keeping them physically separate is a useful way to reduce the risk of losing all copies of your data.

## Requirements

- Microsoft Windows.
- A FRITZ!Box with FRITZ!NAS functionality.
- A storage device connected to the FRITZ!Box.
- One or more local backup destinations.
- Network access to the FRITZ!NAS.
- Valid credentials with permission to access the data being synchronized.

`ROBOCOPY` is included with supported Windows versions.

## Installation

1. Download the latest available FRITZ!SYNC release.
2. Extract the archive.
3. Place `FRITZ!SYNC.BAT` in a directory included in the Windows PATH, if you want to launch it from any command prompt.
4. Configure the source, drive and destination values.
5. Run the application.

The original configuration method uses the custom variables inside the Batch source code.

## Configuration

FRITZ!SYNC can be configured through custom variables or launched with command-line arguments.

The main configuration variables are:

```batch
REM --------------------------------------------------
REM CUSTOM VARIABLES
REM --------------------------------------------------

SET SOURCE=192.168.100.1

SET DRIVE=FRITZ!NAS

SET DESTINATION_01=F:
SET DESTINATION_02=H:
SET DESTINATION_03=I:

SET DESTINATION_04=
SET DESTINATION_05=
SET DESTINATION_06=
SET DESTINATION_07=
SET DESTINATION_08=
SET DESTINATION_09=
SET DESTINATION_10=

REM --------------------------------------------------
```

### SOURCE

Specifies the IP address or hostname of the FRITZ!Box.

Examples:

```batch
SET SOURCE=fritz.box
SET SOURCE=fritz.nas
SET SOURCE=192.168.100.1
```

Using an IP address can help avoid hostname-resolution problems.

### DRIVE

Specifies the name of the storage device connected to the FRITZ!Box.

Example:

```batch
SET DRIVE=FRITZ!NAS
```

### DESTINATION_01 – DESTINATION_10

These variables specify the local drives that will receive the synchronized data.

Example:

```batch
SET DESTINATION_01=F:
SET DESTINATION_02=H:
SET DESTINATION_03=I:
```

Destinations are processed in ascending numerical order. If you configure two destinations, use `DESTINATION_01` and `DESTINATION_02`.

Leave unused variables empty.

## Command-Line Usage

Starting with version 1.2, FRITZ!SYNC supports command-line arguments.

The general syntax is:

```text
FRITZ!SYNC [SOURCE] [DRIVE] [DESTINATION:] [/PARAMETER]
```

Where:

| Argument | Description |
|---|---|
| `SOURCE` | FRITZ!Box IP address or hostname |
| `DRIVE` | Name of the drive connected to the FRITZ!Box |
| `DESTINATION:` | Local destination drive |
| `/PARAMETER` | Optional execution parameter |

Example:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I:
```

This command synchronizes the `FRITZ!NAS` drive available through the specified FRITZ!Box with the local `I:` drive.

When command-line arguments are supplied, the destination specified on the command line takes priority over `DESTINATION_01`.

The remaining configured destinations can still be processed according to their respective variables.

## Command-Line Parameters

| Parameter | Description |
|---|---|
| `/?` | Displays the command-line help |
| `/SIM` | Simulates synchronization without applying changes |
| `/SHUTDOWN` | Shuts down the computer after synchronization |

Only one execution parameter can be used at a time.

### Examples

Display help:

```batch
FRITZ!SYNC /?
```

Run a simulation:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I: /SIM
```

Synchronize and shut down:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I: /SHUTDOWN
```

Run a standard synchronization:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I:
```

## Simulation Mode

The `/SIM` parameter allows you to inspect the changes that would be applied during synchronization without actually modifying the destination.

This is particularly useful when:

- Configuring FRITZ!SYNC for the first time.
- Changing the source or destination.
- Checking the consequences of a synchronization.
- Identifying files and directories that would be added, modified or deleted.

After the simulation, inspect the generated log file.

If the proposed changes are correct, run FRITZ!SYNC again without `/SIM` to perform the actual synchronization.

## Automatic Shutdown

The `/SHUTDOWN` parameter instructs FRITZ!SYNC to shut down the computer after the synchronization process has completed.

This feature is useful for long-running operations, particularly when backups are performed overnight.

Example:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I: /SHUTDOWN
```

## Multiple Backup Destinations

FRITZ!SYNC can be configured to synchronize data with up to ten destinations.

For example:

```batch
SET DESTINATION_01=F:
SET DESTINATION_02=H:
SET DESTINATION_03=I:
```

The application processes the configured destinations in numerical order.

Alternatively, you can launch separate synchronization commands:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS G:
FRITZ!SYNC 192.168.100.1 FRITZ!NAS H:
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I:
```

To shut down the computer after the final synchronization:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS G:
FRITZ!SYNC 192.168.100.1 FRITZ!NAS H:
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I: /SHUTDOWN
```

## Scheduled Synchronization

FRITZ!SYNC is designed to operate without requiring interactive input during synchronization.

This makes it suitable for automation through Windows Task Scheduler.

You can create scheduled tasks for different backup frequencies and destinations.

For example, you could maintain:

- A monthly backup on one external drive.
- A less frequent backup on a second external drive.
- Additional copies stored in separate physical locations.

The command-line interface also makes it possible to integrate FRITZ!SYNC into custom Batch scripts.

### Example Batch script

```batch
@ECHO OFF

TITLE AUTOMATIC FRITZ!SYNC

COLOR 02

CLS

CALL FRITZ!SYNC 192.168.100.1 FRITZ!NAS I:

CALL FRITZ!SYNC 192.168.100.1 CLOUD K:
```

When calling another Batch file from a Batch script, use `CALL` so that execution returns to the calling script.

## Log Files

FRITZ!SYNC generates log files to keep a record of synchronization operations.

Starting with version 1.2, logs are stored under:

```text
C:\FRITZ!SYNC\LOG
```

A separate directory is created for each synchronized FRITZ!Box drive.

The log files are named using a timestamp, allowing you to retain the history of previous synchronization sessions.

Example directory structure:

```text
C:\
└── FRITZ!SYNC
    └── LOG
        ├── FRITZ!NAS
        │   ├── 20260726195048.LOG
        │   └── 20260726100407.LOG
        └── CLOUD
            └── 20260726195149.LOG
```

Inspect the log after each synchronization to identify possible errors or unexpected file transfers.

## Destination Drive Protection

Starting with version 1.3, FRITZ!SYNC introduces an additional validation mechanism intended to prevent synchronization with an incorrectly identified destination drive.

The destination drive must have the same name as the source drive.

| Source drive | Destination drive | Result |
|---|---|---|
| `DISK_01` | `DATA` | Not authorized |
| `DISK_02` | `EXTRA` | Not authorized |
| `DISK_01` | `DISK_01` | Authorized |
| `DISK_02` | `DISK_02` | Authorized |

For example, if the source drive is named `DISK_02`, the destination must also be named `DISK_02`.

Pay attention to spaces and underscores. A drive named `DISK 02` may be displayed by the FRITZ!Box as `DISK_02`.

This validation helps reduce the possibility of accidentally synchronizing data to an unintended drive.

## Verifying Your Backup

After synchronization, it is good practice to verify that the destination contains the expected data.

Some useful checks include:

1. Inspect the synchronization log.
2. Compare the number of files in the source and destination.
3. Check that the expected directories are present.
4. Test individual files by comparing their MD5 checksums.
5. Run another synchronization to confirm that no unexpected changes are detected.

For large collections of data, comparing file counts and checksums can help identify incomplete or corrupted copies.

## Troubleshooting

### ROBOCOPY error 87 (0x00000057)

This error can occur when attempting to copy a file larger than 4 GB to a FAT32-formatted destination.

FAT32 does not support individual files larger than 4 GB.

Consider using NTFS for Windows backup drives when compatibility requirements allow it.

### Unexpected files being copied again

Differences in file timestamps can cause `ROBOCOPY` to consider otherwise identical files as different.

This can happen when synchronizing between file systems with different timestamp precision.

Inspect the log and investigate the source and destination file properties before repeating large synchronization operations.

### Missing files or directories

Check:

- The source address.
- The configured drive name.
- The destination drive letter.
- Network connectivity.
- FRITZ!NAS access permissions.
- Windows credentials used to access the network share.

### Access problems

Make sure that the Windows account used to run FRITZ!SYNC has permission to access the required FRITZ!NAS directories and write to the destination.

## Technical Details

FRITZ!SYNC is written in Windows Batch and uses `ROBOCOPY` to perform file synchronization.

The original implementation uses the following command structure:

```batch
ROBOCOPY "%SOURCE%" "%DESTINATION_01%" /MIR /R:3 /W:30 /NP /ETA /UNILOG:"%LOG_01%\%CODE%.LOG" /TEE
```

| Parameter | Function |
|---|---|
| `/MIR` | Mirrors the source directory structure and contents |
| `/R:3` | Retries failed operations three times |
| `/W:30` | Waits 30 seconds between retries |
| `/NP` | Suppresses per-file progress percentages |
| `/ETA` | Displays estimated completion times |
| `/UNILOG` | Writes a Unicode log file |
| `/TEE` | Displays output while also writing it to the log |

The exact implementation may vary between releases.

## Project Information

**Project:** FRITZ!SYNC  
**Author:** Leonardo Pumo  
**Website:** [Il Favoloso Mondo di Leo](https://ilfavolosomondodileo.wordpress.com/)  
**Article:** [How to Back Up a FRITZ!NAS](https://ilfavolosomondodileo.wordpress.com/2026/05/19/come-eseguire-il-backup-di-un-fritznas/)

FRITZ!SYNC is part of the software and technical projects published on *Il Favoloso Mondo di Leo*.

---

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)
