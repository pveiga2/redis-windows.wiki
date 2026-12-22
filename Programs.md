Each release has two zips. `Redis-<release>-Windows-x64-msys2.zip` holds the Redis programs; `Redis-<release>-Windows-x64-msys2-with-Service.zip` holds the same plus `RedisService.exe` and `RedisManager.exe`.

## Versions

| What | Version |
|------|---------|
| The Redis programs (`redis-server.exe`, `redis-cli.exe` and the others) | The official Redis version, for example 8.12.2 |
| `RedisService.exe` and `RedisManager.exe` | Their own version, one number for both, starting at 1.0.0. Both also name the Redis they shipped with |
| The release | `<Redis version>-r<number>`, for example `8.12.2-r2`. A higher number is a newer release of the same Redis version, for example with only `RedisService.exe` and `RedisManager.exe` updated |

Up to release 8.12.2 (the first one, without a number), `RedisService.exe` and `RedisManager.exe` carried the Redis version. So 1.0.0 is newer than their "8.12.2".

## Files

| File | Purpose |
|------|---------|
| `redis-server.exe` | The Redis server |
| `redis-cli.exe` | Command-line client: run commands, open an interactive prompt, check latency, find big keys, take a backup |
| `redis-benchmark.exe` | Load generator that measures how many requests per second a server handles |
| `redis-sentinel.exe` | Redis Sentinel: watches a primary and its replicas and fails over automatically. A copy of `redis-server.exe`; Redis picks the mode from the file name |
| `redis-check-rdb.exe` | Checks an RDB snapshot (`dump.rdb`) for corruption. A copy of `redis-server.exe` |
| `redis-check-aof.exe` | Checks, and can repair, an append-only file. A copy of `redis-server.exe` |
| `RedisService.exe` | Only in the `with-Service` zip. Runs redis-server as a Windows service, or in the foreground, and accepts normal Windows paths |
| `RedisManager.exe` | Only in the `with-Service` zip. A window to list, start, stop, add and remove the Redis services on a PC (see [RedisManager](RedisManager)) |
| `start.bat` | Double-click to run `redis-server.exe redis.conf` from the zip's folder |
| `redis.conf` | Default server configuration (loopback only, port 6379, at most 2000 clients). See the [configuration guide](https://github.com/pveiga2/redis-windows/tree/main/docs/config) |
| `sentinel.conf` | Example Sentinel configuration |
| `LICENSE`, `NOTICE` | The Apache License 2.0 of the repository's own files, with its disclaimer of warranty and limitation of liability, and the credit to the redis-windows team (in releases after 8.12.2) |
| `THIRD-PARTY-NOTICES.md`, `licenses\` | The licenses of Redis, the DLLs and the other third-party parts, and where their source code is (in releases after 8.12.2; see [License](Home#license)) |
| `msys-*.dll` | Runtime libraries the Redis programs need; keep them next to the exes (see [Requirements and Security](Requirements-and-Security#requirements)) |

The examples below are for Command Prompt, run from the folder the zip was extracted to. In PowerShell, put `.\` in front of the program name (`.\redis-cli.exe PING`). The Redis programs take absolute paths in the `/cygdrive/<drive>/...` form (see [Paths and Data](Paths-and-Data#redis-serverexe-and-cygdrive-paths)); relative paths work as they are.

## Examples

### redis-server.exe

```cmd
rem Start with the bundled config; Ctrl+C stops it (and saves, if redis.conf has save points)
redis-server.exe redis.conf

rem Config file plus overrides on the command line
redis-server.exe /cygdrive/c/redis/redis.conf --port 6380 --dir /cygdrive/d/data/redis

rem Show the version and build details
redis-server.exe --version
```

To run Redis as a Windows service that restarts it after a crash, use [`RedisService.exe`](RedisService) instead.

### redis-cli.exe

```cmd
rem Interactive prompt on the local server (type QUIT to leave)
redis-cli.exe

rem Run one command and exit
redis-cli.exe PING
redis-cli.exe SET mykey myvalue
redis-cli.exe GET mykey

rem Another host, port and database number
redis-cli.exe -h 10.0.0.5 -p 6380 -n 2 INFO server

rem With a password: ask for it, or set it in the environment, rather than
rem typing it on the command line (-a), where other users can see it
redis-cli.exe --askpass PING
set REDISCLI_AUTH=s3cret
redis-cli.exe PING

rem Over TLS
redis-cli.exe --tls --cacert ca.crt -h redis.example.local -p 6380 PING

rem Health and troubleshooting
redis-cli.exe INFO memory
redis-cli.exe --latency
redis-cli.exe --stat
redis-cli.exe --bigkeys
redis-cli.exe --scan --pattern "session:*"

rem Repeat a command: 5 times, 1 second apart
redis-cli.exe -r 5 -i 1 DBSIZE

rem Copy the server's current data to a local RDB file (a backup)
redis-cli.exe --rdb backup.rdb

rem Save and stop the server
redis-cli.exe SHUTDOWN
```

`--rdb` asks the server for a full copy, the way a replica does, so it needs the `SYNC` command; it works on a password-protected server only with a user that may run it.

### redis-benchmark.exe

The benchmark writes test keys (`key:*`, `counter:*`, `mylist`, `myset` and others) and loads the server, so run it against a test server, never production.

```cmd
rem Default run: every test, 100,000 requests, 50 parallel connections
redis-benchmark.exe

rem Only SET and GET, one result line per test
redis-benchmark.exe -t set,get -q

rem Another server, 200,000 requests, 100 connections, 1 KB values,
rem random keys from a set of 100,000
redis-benchmark.exe -h 10.0.0.5 -p 6380 -n 200000 -c 100 -d 1024 -r 100000 -t set,get -q

rem Pipeline 16 commands per round trip
redis-benchmark.exe -t set,get -P 16 -q

rem Use database 15, with a password, and write CSV
redis-benchmark.exe --dbnum 15 -a s3cret -t set,get --csv

rem Benchmark one specific command
redis-benchmark.exe -n 100000 -q LPUSH mylist element
```

If `CONFIG` is renamed or disabled on the server, the benchmark prints a warning that it couldn't read the server's settings and runs anyway.

### redis-sentinel.exe

Sentinel rewrites its config file as it runs, so give it its own writable copy. Before the first start, change `dir` (`/tmp` in the example file) and `pidfile` (`/var/run/...`) to folders that exist, and set `sentinel monitor` to your primary. The example file also has `protected-mode no`; add a `bind` line or a password before exposing it to a network.

```cmd
rem Start Sentinel (default port 26379)
redis-sentinel.exe sentinel.conf

rem Same thing, through redis-server
redis-server.exe sentinel.conf --sentinel

rem Ask Sentinel which server is the current primary
redis-cli.exe -p 26379 SENTINEL get-master-addr-by-name mymaster
```

### redis-check-rdb.exe

```cmd
rem Check a snapshot; stop Redis first, or check a copy
redis-check-rdb.exe dump.rdb
redis-check-rdb.exe /cygdrive/d/data/redis/dump.rdb
```

### redis-check-aof.exe

Only needed when `appendonly yes` is set. Since Redis 7 the AOF is a folder (`appendonlydir`) with a manifest file; pass the manifest.

```cmd
rem Check the AOF
redis-check-aof.exe /cygdrive/d/data/redis/appendonlydir/appendonly.aof.manifest

rem Repair it: cuts off a damaged tail (the writes in it are lost). Back up the folder first
redis-check-aof.exe --fix /cygdrive/d/data/redis/appendonlydir/appendonly.aof.manifest
```

`RedisService.exe` and `RedisManager.exe` have pages of their own: [RedisService](RedisService) and [RedisManager](RedisManager).
