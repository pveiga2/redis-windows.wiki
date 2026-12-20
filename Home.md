# Redis for Windows

[![Release](https://img.shields.io/github/v/release/pveiga2/redis-windows)](https://github.com/pveiga2/redis-windows/releases)

Compiled from official Redis source for Windows.

This wiki is the documentation of this build: how to install and run it, how the Windows service works, and how releases are built and checked. The source code is in the [repository](https://github.com/pveiga2/redis-windows).

## Quick Start

```cmd
# After download and extract
redis-server.exe redis.conf

# Or use RedisService (recommended)
RedisService.exe run --foreground

# Manage the Redis services in a window (with-Service zip; asks for administrator rights)
RedisManager.exe
```

Download a release from [Releases](https://github.com/pveiga2/redis-windows/releases). Take `Redis-<version>-Windows-x64-msys2-with-Service.zip` to run Redis as a Windows service (recommended for servers), or `Redis-<version>-Windows-x64-msys2.zip` for the Redis programs only. [Programs](Programs) lists what is in each zip.

## Pages

| Page | What it covers |
|------|----------------|
| [Programs](Programs) | The files in the zips, with command examples for each program |
| [Paths and Data](Paths-and-Data) | Windows paths versus `/cygdrive/` paths, folders on other drives, keeping data across restarts |
| [RedisService](RedisService) | Running Redis in the foreground or as a Windows service, and every command-line option |
| [Service Settings](Service-Settings) | Start type, restarts after a failure, service account and folder rights, log files, Event Log IDs |
| [RedisManager](RedisManager) | The window that lists, starts, stops, adds and removes Redis services |
| [Migrating from WinSW](Migrating-from-WinSW) | Moving a WinSW-wrapped Redis service to RedisService |
| [Requirements and Security](Requirements-and-Security) | Supported Windows versions, shipped DLLs, exploit protection, version details |
| [FAQ](FAQ) | Common problems |
| [Building Locally](Building-Locally) | Building and testing on your own PC, and how releases are made |
| [Verifying a Release](Verifying-a-Release) | Checking hashes, build provenance and the maintainer's signature |

Every `redis.conf` option, checked on Windows: the [configuration guide](https://github.com/pveiga2/redis-windows/tree/main/docs/config).

## Acknowledgements

This fork builds on the work of the [redis-windows](https://github.com/redis-windows/redis-windows) maintainers. Code comments and messages were translated to English for our operations team. Thank you!

本仓库 fork 自 [redis-windows](https://github.com/redis-windows/redis-windows)，建立在原维护者的工作之上。为方便我们的运维团队阅读，代码注释和提示信息已翻译为英文。衷心感谢！

## Disclaimer

This project is not affiliated with, endorsed by, or sponsored by Redis Ltd. The license provided here applies only to this repository, not to the official Redis project.

This is recommended for local development only. For production environments, please follow Redis official guidance and deploy on Linux. This project is not responsible for any losses caused by its use.
