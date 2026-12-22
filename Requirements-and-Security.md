## Requirements

The zips are self-contained: nothing needs to be installed first. No Visual C++ Redistributable, no .NET runtime, no MSYS2 or Cygwin.

- **Windows:** 64-bit Windows 10 or Windows Server 2016 or later (the minimum of the MSYS2 runtime; .NET 10 needs the same or older).
- **Redis programs** (`redis-server.exe`, `redis-cli.exe`, `redis-benchmark.exe`, `redis-sentinel.exe`, `redis-check-*.exe`) load only DLLs shipped in the same folder plus Windows' own system DLLs. Keep the DLLs next to the exes:

  | Shipped DLL | What it is |
  |-------------|------------|
  | `msys-2.0.dll` | MSYS2 runtime (POSIX layer). Uses only Windows system DLLs (`kernel32`, `ntdll`, and at run time `ws2_32`, `advapi32`, `iphlpapi` and similar) |
  | `msys-crypto-4.dll`, `msys-ssl-4.dll` | OpenSSL, for TLS. Also uses Windows' `crypt32.dll` |
  | `msys-gcc_s-seh-1.dll` | GCC support library |
  | `msys-stdc++-6.dll` | C++ library. No shipped program loads it; kept as in upstream packages |

- **`RedisService.exe`** is a self-contained .NET 10 single-file app: the .NET runtime is inside the exe. It uses the Universal C Runtime (`api-ms-win-crt-*.dll`), which is part of Windows 10 and Windows Server 2016 and later, and other Windows system DLLs only.
- **`RedisManager.exe`** runs on the .NET Framework 4.6.2 or later, which is part of Windows 10 and Windows Server 2016 and later and is kept up to date by Windows Update.

Checked from the import tables of the 8.12.2 release files.

## Exploit protection

The Redis programs are marked DEP-compatible (64-bit Windows enforces DEP for them in any case). They are not built for ASLR: MSYS2's `fork()` emulation, which Redis uses for background saves, needs the program at the same address in both processes, so don't force "Mandatory ASLR" on them in Windows Exploit Protection. GCC can't build Control Flow Guard. `RedisService.exe` has ASLR (high entropy), DEP and Control Flow Guard. `RedisManager.exe` has ASLR (high entropy) and DEP; it holds only .NET code, which Control Flow Guard doesn't apply to. Every exe has an application manifest: targets Windows 10 and later, accepts long paths, and runs with the rights of whoever starts it (never asks for elevation), except `RedisManager.exe`, which asks for administrator rights. The release build checks all of this (`scripts/check-exes.ps1`).

## Icon

Every exe carries the project icon, `assets/redis-windows.ico` (drawn from `assets/redis-windows.svg`), a yellow R on a dark tile. It is this project's own mark, not the Redis logo.

## Build information

`RedisService.exe --version` prints its own version, the Redis version it shipped with, what `redis-server.exe` next to it reports, the commit of this repository it was built from and the SHA-256 of `toolchain/toolchain.lock`. `RedisManager.exe` records the same and shows it under About.

## Version details

Right-click an exe, Properties > Details shows its description, version, product name and copyright line. The Redis programs show the Redis version and the product name "Redis &lt;version&gt; for Windows (redis-windows fork build)"; `RedisService.exe` and `RedisManager.exe` show their own version and "Redis for Windows tools (shipped with Redis &lt;version&gt;)" (see [Versions](Programs#versions)). The Redis programs are marked English (United States); `RedisService.exe` and `RedisManager.exe`, like every .NET app, show Language Neutral. `redis-sentinel.exe`, `redis-check-aof.exe` and `redis-check-rdb.exe` are copies of `redis-server.exe` (Redis picks the mode from the file name), so they show its details. The DLLs are MSYS2's and OpenSSL's own files and keep their own details. These builds are not official Redis Ltd releases.

## Technical details

- Build toolchain: MSYS2, every package pinned in `toolchain/toolchain.lock`
- Service wrapper: .NET 10.0
- Path handling: RedisService auto-converts Windows ↔ Cygwin paths
