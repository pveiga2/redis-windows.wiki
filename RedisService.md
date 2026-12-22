Only in the `with-Service` zip. `RedisService.exe` runs `redis-server.exe` as a Windows service, or in the foreground, and accepts normal Windows paths: it converts them to the `/cygdrive/...` form Redis needs (see [Paths and Data](Paths-and-Data)).

## Examples

```cmd
rem Run Redis in this window, with Windows paths
RedisService.exe run --foreground -c C:\redis\redis.conf --dir D:\data\redis

rem Install and start as a Windows service (needs an administrator prompt)
RedisService.exe install -c C:\redis\redis.conf --dir D:\data\redis --start-mode delayed-auto

rem Stop, start and remove the service
net stop Redis
net start Redis
RedisService.exe uninstall

rem Version, the Redis version it shipped with, build commit and toolchain hash
RedisService.exe --version
```

Every option is in the [CLI reference](#cli-reference) below; service behaviour is under [Service Settings](Service-Settings).

## Run in the foreground or as a service

Automatically handles path conversion. Use native Windows paths.

```cmd
# Run in foreground
RedisService.exe run --foreground --port 6379 --dir C:\redis-data

# Install as Windows service
RedisService.exe install -c C:\config\redis.conf --dir D:\data\redis --port 6379
net start Redis

# Uninstall service
RedisService.exe uninstall
```

## How the service runs

What happens from start to stop, and after a crash. The event IDs are in the Windows Application log, source `Redis` (see [Event Log](Service-Settings#event-log)).

```mermaid
flowchart TD
    A["Windows starts the service"] --> B["RedisService.exe starts redis-server.exe<br/>Event 1000"]
    A -.->|"redis-server.exe can't start"| X["Event 1003"]
    B --> C{"What ends it?"}
    C -->|"net stop, Stop in RedisManager"| D["RedisService sends SHUTDOWN with redis-cli"]
    D --> E{"Redis exits within<br/>--shutdown-timeout?"}
    E -->|yes| F["Redis has saved as redis.conf says<br/>Event 1001, service stopped"]
    E -->|no| G["redis-server.exe is killed<br/>Event 1004, unsaved writes lost"]
    C -->|"redis-server.exe exits by itself"| H["Service stops with an error<br/>Event 1002"]
    H --> I["Windows waits 5 s, 10 s,<br/>then 30 s, set by<br/>--restart-delays"]
    I --> A
```

## CLI reference

```cmd
RedisService.exe [command] [options]

Commands:
  install       Install as Windows service
  uninstall     Uninstall Windows service
  run           Run Redis (default)

Options:
  -c, --config <FILE>      Config file path
  --port <PORT>            Server port
  --dir <DIRECTORY>        Data directory
  --loglevel <LEVEL>       Log level (debug/verbose/notice/warning)
  --shutdown-timeout <SEC> Seconds to wait for Redis to save and exit on stop (default: 60)
  --log-dir <DIRECTORY>    Write log files there (see Service Settings > Log files)
  --log-mode <MODE>        append, reset, roll, roll-by-size or none (default: roll-by-size)
  --log-size <KB>          Size at which roll-by-size starts a new file (default: 10240)
  --log-keep <N>           Rolled files to keep (default: 8)
  --log-name <NAME>        Log file name prefix (default: the service name)
  -f, --foreground         Run in foreground
  --service-name <NAME>    Service name (default: Redis)
  --display-name <NAME>    Service display name
  --description <TEXT>     Service description
  --start-mode <MODE>      Startup type: auto, delayed-auto, manual, disabled (default: auto)
  --restart-delays <S,..>  Seconds before each restart after a failure; the last one
                           repeats (default: 5,10,30; none to turn restarts off)
  --account <NAME>         Service account (default: NT SERVICE\<service name>;
                           LocalService or NetworkService for the built-in accounts;
                           LocalSystem for the old, fully privileged behaviour)
  --password <PASSWORD>    Password for --account, only for a regular user
  -h, --help               Show help
  -v, --version            Show the version, the Redis version and build details
```

Log files, start types, restart delays and accounts are explained in [Service Settings](Service-Settings). Moving from WinSW: [Migrating from WinSW](Migrating-from-WinSW).
