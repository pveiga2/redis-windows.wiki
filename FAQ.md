## redis-server.exe can't find config file?

Use Cygwin path format:
```cmd
redis-server.exe /cygdrive/c/config/redis.conf
```

Or use [`RedisService.exe`](RedisService), which handles path conversion automatically. More in [Paths and Data](Paths-and-Data).

## Log says "maxclients has been reduced to 3168"?

Redis's own default is `maxclients 10000`, but the MSYS2 runtime lets a process open only about 3,200 files, so Redis lowers the limit to 3168 at startup and logs:

```
You requested maxclients of 10000 requiring at least 10032 max file descriptors.
Server can't set maximum open files to 10032 because of OS error: Operation not permitted.
Current maximum open files is 3200. maxclients has been reduced to 3168 to compensate for low ulimit. If you need higher maxclients increase 'ulimit -n'.
```

It is harmless, but 3168 can't be reached either: Windows refuses new connections at about 2,047 (Redis keeps running and serving the clients already connected). The `redis.conf` and `sentinel.conf` in the zips set `maxclients 2000`, so the warning doesn't appear and a client past the limit gets Redis's "max number of clients reached" error. You see the warning when Redis starts without a config file, or with one that doesn't set `maxclients`; set `maxclients 2000` (or lower) there. See [`maxclients`](https://github.com/pveiga2/redis-windows/blob/main/docs/config/clients.md#maxclients) in the configuration guide.

## Data lost after restart?

1. Always specify `--dir` option
2. Use graceful shutdown (`redis-cli SHUTDOWN` or `Ctrl+C`), don't kill the process
3. Use the same `--dir` when restarting
