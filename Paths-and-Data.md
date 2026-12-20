[`RedisService.exe`](RedisService) takes normal Windows paths and converts them for Redis, so with it none of this page's path rules apply. They matter when you start `redis-server.exe` or the other Redis programs directly.

## redis-server.exe and /cygdrive paths

**Important:** This build uses the MSYS2 runtime. Command-line paths must use the Cygwin-style `/cygdrive/<drive>/` format.

```cmd
# ✅ Correct - Cygwin path format
redis-server.exe /cygdrive/c/config/redis.conf --dir /cygdrive/d/data --port 6379

# ❌ Wrong - Windows paths not supported
redis-server.exe C:\config\redis.conf --dir D:\data
```

**Path Conversion:**

| Windows | Cygwin |
|---------|--------|
| `C:\path` | `/cygdrive/c/path` |
| `D:\path` | `/cygdrive/d/path` |
| `.\data` | `./data` (relative works as-is) |

**In config file:** Use forward slashes (Windows style with `/`).

```conf
# Recommended in redis.conf
dir C:/redis/data
logfile C:/redis/logs/redis.log
```

## Folders on other drives

Config, data, and program can be in any location:

```cmd
# Program: C:\redis\RedisService.exe
# Config:  D:\config\redis.conf
# Data:    E:\data\redis

RedisService.exe run -c D:\config\redis.conf --dir E:\data\redis --foreground
```

## Keeping data across restarts

Data is saved automatically on shutdown. `RedisService.exe` correctly passes `--dir` to ensure data is saved to the specified directory.

```cmd
# Start
RedisService.exe run --foreground --dir C:\redis-data

# Write data
redis-cli SET mykey myvalue

# Graceful shutdown
redis-cli SHUTDOWN

# Restart - data persists
redis-cli GET mykey   # Returns "myvalue"
```

If data is still lost, see [Data lost after restart?](FAQ#data-lost-after-restart) in the FAQ.
