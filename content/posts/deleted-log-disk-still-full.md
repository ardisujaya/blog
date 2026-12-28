---
title: "Deleted a big log, but the disk is still full"
date: 2026-12-28T20:00:00+08:00
draft: false
tags: ["linux", "troubleshooting"]
summary: "You rm a big log file, but df still says the disk is full. Here is why, and how to fix it."
---

## The issue

The disk is full, so you delete a big log file:

```bash
sudo rm /var/log/app.log
```

The file is gone, but `df -h` still shows the disk as full. `du` doesn't show what is using the space either.

## Why it happens

`rm` only removes the file's name. If a service still has the file open, Linux keeps the data on disk until the service closes it.

## The solution

**1. Find the deleted file that is still open:**

```bash
sudo lsof -nP +L1
```

Example output, shortened:

```text
COMMAND   PID  FD  SIZE/OFF   NAME
app      1234  3w  314572800  /var/log/app.log (deleted)
```

**2. Restart the service that holds it:**

```bash
sudo systemctl restart <service>
```

Run `df -h` again. The space should be back.

**Can't restart it now?** If you don't need the log, empty it using the PID and the FD number from step 1:

```bash
sudo truncate -s 0 /proc/1234/fd/3
```

## Next time

Don't `rm` a log that is in use. Empty it instead:

```bash
sudo truncate -s 0 /var/log/app.log
```
