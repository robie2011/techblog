# Docker JSON Logs: Limit, Check, Reset

Docker can limit container log growth globally through `daemon.json`, and those defaults apply to newly created containers that use the selected log driver.[1][2]

## Set a global max log size

Add or edit `/etc/docker/daemon.json` like this:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "5"
  }
}
```

`max-size` defines the size of each log file, and `max-file` defines how many rotated files Docker keeps for each container.[1][3]

After changing the file, restart Docker:

```bash
sudo systemctl restart docker
```

The new defaults affect newly created containers, not existing ones.[1][4][5]

## Check the size of existing log files

Docker JSON logs are typically stored under `/var/lib/docker/containers/<container-id>/<container-id>-json.log`.[6][7]

To list the biggest current JSON log files:

```bash
sudo find /var/lib/docker/containers -name '*-json.log' -printf '%s %p\n' \
  | sort -nr \
  | head -20
```

To show them in human-readable form:

```bash
sudo find /var/lib/docker/containers -name '*-json.log' -exec ls -lh {} + | sort -k5 -h
```

## Reset a log file to zero

To empty all Docker JSON logs without deleting the files:

```bash
sudo truncate -s 0 /var/lib/docker/containers/*/*-json.log
```

`truncate -s 0` clears the file contents while keeping the file in place so Docker can continue writing to it.[8][6]

This is useful as a one-time cleanup, but long-term control should come from log rotation settings rather than repeated manual truncation.[9][10]
