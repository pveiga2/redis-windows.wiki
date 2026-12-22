# Redis for Windows

[![Release](https://img.shields.io/github/v/release/pveiga2/redis-windows)](https://github.com/pveiga2/redis-windows/releases)

Compiled from official Redis source for Windows.

> **Built on the work of the [redis-windows](https://github.com/redis-windows/redis-windows) team.** This project started as a fork of theirs and would not have been possible without their inspiration and groundwork: the automated MSYS2 build of Redis, its packaging, and the original `RedisService`. Thank you! See [Credits](#credits).

This wiki is the documentation of this build: how to install and run it, how the Windows service works, and how releases are built and checked. The source code is in the [repository](https://github.com/pveiga2/redis-windows).

> **Unofficial build, no warranty, no production claim.** Everything here is provided "AS IS", without warranties or conditions of any kind. The maintainers make no claim that these builds are fit for production or for any other purpose, and accept no responsibility or liability for any loss or damage from using them. If you use them, in production or anywhere else, that is your own decision and your own risk. See the [Disclaimer](#disclaimer).

## Quick Start

```cmd
# After download and extract
redis-server.exe redis.conf

# Or use RedisService (recommended)
RedisService.exe run --foreground

# Manage the Redis services in a window (with-Service zip; asks for administrator rights)
RedisManager.exe
```

Download a release from [Releases](https://github.com/pveiga2/redis-windows/releases). Take `Redis-<release>-Windows-x64-msys2-with-Service.zip` to run Redis as a Windows service, or `Redis-<release>-Windows-x64-msys2.zip` for the Redis programs only. [Programs](Programs) lists what is in each zip.

**Two versions:** the Redis programs have the official Redis version (8.12.2); `RedisService.exe` and `RedisManager.exe` are this project's own programs and have their own version (1.0.0 and up). See [Versions](Programs#versions).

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

## Credits

**The [redis-windows](https://github.com/redis-windows/redis-windows) team.** This project would not have been possible without them. They worked out how to build Redis for Windows with MSYS2 automatically, packaged it, wrote the original `RedisService`, and shared all of it under the Apache License 2.0. This project started as a fork of their repository and still builds on that groundwork. If it is useful to you, please give [their project](https://github.com/redis-windows/redis-windows) a star too. Thank you!

本项目最初 fork 自 [redis-windows](https://github.com/redis-windows/redis-windows)。没有 redis-windows 团队的启发和奠基工作，就不会有本项目。衷心感谢！

It also stands on the work of [Redis](https://github.com/redis/redis), [MSYS2](https://www.msys2.org), [Cygwin](https://cygwin.com), [OpenSSL](https://openssl-library.org), [GCC](https://gcc.gnu.org) and [.NET](https://github.com/dotnet/dotnet).

## License

The repository's own files, `RedisService.exe` and `RedisManager.exe` are under the [Apache License 2.0](https://github.com/pveiga2/redis-windows/blob/main/LICENSE). The Redis programs are under Redis's own licenses (RSALv2, SSPLv1 or AGPLv3, at your choice); this project redistributes them, slightly modified, under the AGPLv3. The DLLs and other third-party parts have their own licenses. [THIRD-PARTY-NOTICES.md](https://github.com/pveiga2/redis-windows/blob/main/THIRD-PARTY-NOTICES.md) lists each component, the changes made to Redis, and where the source code is.

## Disclaimer

This project is not affiliated with, endorsed by, or sponsored by Redis Ltd. These are not official Redis releases, and Redis Ltd does not support Redis on Windows. The Apache License 2.0 applies only to the repository's own files, not to Redis, which is under its own licenses (see [License](#license)). Redis is a registered trademark of Redis Ltd. Any rights therein are reserved to Redis Ltd.

**No warranty, no liability.** Everything in this repository, its wiki and its releases (source code, scripts, programs, configuration files, documentation and the configuration guide) is provided on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied, including, without limitation, any warranties or conditions of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A PARTICULAR PURPOSE. In no event shall the maintainers or contributors be liable for any damages arising from its use, as set out in sections 7 and 8 of the [LICENSE](https://github.com/pveiga2/redis-windows/blob/main/LICENSE).

**No production claim.** The maintainers make no claim or recommendation that these builds are suitable for production use, and nothing in this wiki, the repository or its release notes is meant as one. The tests and checks described here show only that those checks passed when a release was built; they are not a promise about your workload, data or environment. Whether to use these builds, in production or anywhere else, is your own decision and your own responsibility: test them for your use and keep your own backups. For production, Redis's official guidance is to run Redis on Linux.
