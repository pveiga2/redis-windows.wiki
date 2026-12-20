How a service installed with [`RedisService.exe install`](RedisService) behaves. All of it is set by `install` options ([CLI reference](RedisService#cli-reference)).

## Start type

`--start-mode delayed-auto` installs the service as "Automatic (Delayed Start)": Windows starts it shortly after the other automatic services. `auto`, `manual` and `disabled` are also accepted. `install` starts an `auto` or `delayed-auto` service right away.

## Restart after a failure

If redis-server exits while the service should be running, the service stops with an error and Windows restarts it. The default delays are 5 s, 10 s, then 30 s for every later failure; the failure count resets after a day. Change them with `--restart-delays`, e.g. `--restart-delays 120,300` restarts after 2 minutes, then every 5 minutes.

## Service account and folder access

By default the service runs as its own low-privilege virtual account, `NT SERVICE\<service name>`. `install` gives that account (or the one set with `--account`) read access to the config file and write access to:

- the data folder: `--dir`, or `dir` from redis.conf;
- the folder of redis.conf's `logfile`;
- `--log-dir`.

Relative paths in redis.conf are resolved the way Redis resolves them: `dir` against the program folder (the service's working directory) and `logfile` against `dir`. Write access to the program folder itself is never granted, so keep data and logs in other folders.

## Log files

With `--log-dir`, the service writes three files there, named like WinSW's:

| File | Content |
|------|---------|
| `<name>.wrapper.log` | The service's own messages: starts, stops, crashes, restarts |
| `<name>.out.log` | Redis standard output |
| `<name>.err.log` | Redis standard error (also sent to the Windows event log) |

`<name>` is the service name unless `--log-name` is given. Redis writes its main log to the `logfile` set in redis.conf; the `.out.log` file only gets output when `logfile` is empty, or messages printed before Redis opens its logfile.

`--log-mode` decides what happens to `.out.log` and `.err.log`:

| Mode | Behaviour |
|------|-----------|
| `roll-by-size` (default) | Start a new file at `--log-size` KB, keeping `--log-keep` old ones (`<name>.0.out.log` is the newest) |
| `roll` | At each start, rename the previous files to `*.log.old` and start new ones |
| `append` | Always append (files grow without limit) |
| `reset` | Truncate the files at each start |
| `none` | Discard Redis output |

The wrapper log always appends and is rolled by size with the same `--log-size` and `--log-keep`, so it never grows without limit.

## Event Log

The service writes to the Windows Application event log, source `Redis`, so monitoring can alert on these event IDs:

| ID | Level | When |
|----|-------|------|
| 1000 | Information | Redis started (version, PID, config file) |
| 1001 | Information | Redis stopped cleanly after a stop request (it saved according to redis.conf) |
| 1002 | Error | Redis exited unexpectedly; Windows restarts the service |
| 1003 | Error | Redis failed to start |
| 1004 | Error | Redis did not exit in time after a stop request and was killed (unsaved writes lost) |

Other warnings and errors, including Redis's standard error, go there too. Registering the source needs an administrator, so `install` does it; `uninstall` leaves it, so earlier events stay readable. A service installed by an older version writes no events until it is installed again.

A service wrapped with WinSW maps onto these settings as shown in [Migrating from WinSW](Migrating-from-WinSW).
