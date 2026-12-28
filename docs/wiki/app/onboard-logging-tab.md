---
sidebar_position: 20
---

# Blackbox Tab

The Blackbox tab sets where the flight controller records its flight logs, and how much it records. It also saves and erases the logs on a flight controller with a dataflash chip.

To choose settings and read a log, see [Blackbox logging and usage](/docs/wiki/guides/current/Black-Box-logging-and-usage).

## Saving Logs From Dataflash

- **Save flash to file...** saves the dataflash contents to a file on your device.
- **Save & Erase** saves the file, then erases the dataflash.
- **Erase flash** erases the dataflash without saving.

:::note

Saving the flash directly is slow, and large files can be corrupted. Use Mass Storage Device mode when your flight controller supports it.

:::

If you press **Cancel** during Save & Erase before the erase starts, the dataflash is not erased.

## Uploading While You Save

Sign in to your Betaflight account and turn on **Also upload to my Blackbox Logs**. The next save also uploads the log to your account.

The file is always saved first. With Save & Erase, the order is:

1. The log is saved to your file.
2. The log is uploaded to your account.
3. The dataflash is erased.

- If the upload fails, the dataflash is still erased, because the log is already in your file.
- If you press **Cancel** during the upload, the dataflash is not erased.
- If the server does not answer before the save starts, the log is saved without the upload.

The switch is not available when more than 64 MB of the dataflash is used. Flight controllers that log to an SD card do not have this switch. Copy the log to your device and upload it from the Blackbox Logs page.

## Blackbox Logs Page

Open **Blackbox Logs** from the account menu when you are signed in. You do not need to connect a flight controller.

Logs are grouped by craft name. Each log shows its date, firmware, board, number of flights and size. If the flight controller had no clock, the date is the time of the upload.

You can:

- Upload a log file with **Upload log file**.
- Download a log.
- Change the name and description of a log.
- Delete a log. You cannot undo this.

### Limits

- A log can be up to 64 MB.
- A standard account keeps the latest 5 logs. The app asks you before an upload deletes the oldest one.
- Only Blackbox logs are accepted.

### Privacy

Logs can contain GPS positions. Only your account can open them.
