Local builds use exactly the toolchain of the release build: every MSYS2 package, Python and the Linux reference image are pinned with SHA-256 in [`toolchain/toolchain.lock`](https://github.com/pveiga2/redis-windows/blob/main/toolchain/toolchain.lock), the .NET SDK in `global.json` and NuGet packages in `packages.lock.json` (and `RedisManager/packages.lock.json`). CI and local builds run the same scripts and refuse to build if the installed packages don't match the lock exactly.

## Build

```powershell
# From the checkout; everything goes under its parent folder (-Workspace to change it)
powershell -ExecutionPolicy Bypass -File .\scripts\build-local.ps1 -Version 8.12.2
# -CompareRelease  compare with the newest published release of this Redis version, section by section
# -Guide           also make the configuration guide
# -NoService       skip RedisService.exe and RedisManager.exe (when the .NET SDK from global.json isn't installed)
# -Test            run the release build's tests that install nothing (SET/GET, 2,000 clients; 127.0.0.1 only)
# -ServiceTests    also the Windows service tests (elevated PowerShell; installs and removes temporary
#                  RedisCi* services, and registers the Event Log source "Redis", which stays)
# -FullTests       -Test, then Redis's own test suite (about 10 minutes; see below)
```

For a double-click instead: `scripts\rebuild.bat` builds (options are passed on, e.g. `rebuild.bat -Test`), and `scripts\run-full-tests.bat` builds and runs everything with `-FullTests` (`run-full-tests.bat -Unit unit/expire` runs single units on the last build). Both keep the window open at the end and show whether it worked. The checkout's path, and so the workspace's, must not contain spaces: Redis's makefiles can't handle them.

## Redis test suite

`-FullTests` runs Redis's own test suite (`runtest`) on the exes just built. It installs nothing: Tcl and procps, pinned in [`toolchain/test-tools.lock`](https://github.com/pveiga2/redis-windows/blob/main/toolchain/test-tools.lock), are unpacked into a folder of their own. Some upstream tests can't work on MSYS2; [`scripts/test-suite-known.txt`](https://github.com/pveiga2/redis-windows/blob/main/scripts/test-suite-known.txt) lists them, and only other failures count. `scripts\test-suite.ps1 -Unit unit/expire,unit/type/list` runs single units on the last build without rebuilding.

## Output folders

Needs only Windows PowerShell and, for `RedisService.exe` and `RedisManager.exe`, the .NET SDK version in `global.json`. Where things end up (`<workspace>` is the checkout's parent folder):

| Path | What |
|------|------|
| `<workspace>\work\build-<version>\Redis-<version>-Windows-x64-msys2-with-Service\` | The executables, DLLs, `redis.conf`, `RedisService.exe` and `RedisManager.exe`, as in the release zip |
| `<workspace>\work\build-<version>\Redis-<version>-Windows-x64-msys2\` | The same without `RedisService.exe` and `RedisManager.exe` |
| `<workspace>\work\build-<version>\*.zip` | Both folders zipped, laid out like the release zips |
| `<workspace>\work\build-<version>\SHA256SUMS`, `sections.txt`, `toolchain-report.txt` | Hashes, per-section hashes, and every package version used |
| `<workspace>\work\build-<version>\guide\out\config\` | Configuration guide (with `-Guide`) |
| `<workspace>\work\build-<version>\test-results.txt`, `test-tmp\` | Test results and the tests' working files (with `-Test`) |
| `<workspace>\work\test-suite-<version>\results.txt`, `logs\` | Redis test suite results and one log per unit (with `-FullTests`) |
| `<workspace>\toolchain\` | The pinned MSYS2 (one folder per lock), Python and the test suite's tools |
| `<workspace>\_cache\`, `<workspace>\_downloads\` | Downloaded packages, source tarballs and release zips |

Builds of the same commit are meant to have identical code on any machine: the build ID comes from the source date instead of the host name and time, and the build folder is not recorded. `scripts/compare-builds.py` compares two builds section by section.

## From change to release

```mermaid
flowchart TD
    A["Change in a<br/>pull request"] --> B["Build and test locally<br/>build-local.ps1<br/>-Test, or rebuild.bat"]
    B --> C["Merge into main"]
    C --> D["Run Manual Build Redis<br/>with Publish ticked"]
    D --> E["GitHub builds and tests<br/>again, same toolchain.lock"]
    E --> F["Release: zips, SHA256SUMS,<br/>attestations"]
    F --> G["Maintainer checks and signs<br/>sign-release.ps1"]
```

GitHub Actions only runs when started by hand: pull requests don't build there. Test changes locally with `-Test` (and `-ServiceTests` where installing a service is allowed). The release workflow builds and tests everything again on GitHub before it publishes.

GitHub has one workflow to start, **Manual Build Redis** (Actions > Manual Build Redis > Run workflow). It builds and tests the Redis version typed in and, with *Publish* ticked, releases it; [`build-redis.yml`](https://github.com/pveiga2/redis-windows/blob/main/.github/workflows/build-redis.yml) is the build recipe it runs. To move to a new Redis version: change [`.github/redis_latest_version.txt`](https://github.com/pveiga2/redis-windows/blob/main/.github/redis_latest_version.txt) and the version box's default in `manual-redis.yml` together, build and test locally, merge, then run Manual Build Redis with *Publish* and *Mark as Latest Release* ticked.

The release build finds the release number itself: the first release of a Redis version is `-r1`, each further one gets the next number. To release only a new `RedisService.exe` and `RedisManager.exe`: raise their version in [`Directory.Build.props`](https://github.com/pveiga2/redis-windows/blob/main/Directory.Build.props) (one number for both), merge, and run the same workflow with the Redis version unchanged. If their source changed since the last release and the version wasn't raised, the release build stops before building anything.

How to check a published release: [Verifying a Release](Verifying-a-Release).
