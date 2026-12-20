A small window to see and manage the Redis services on a PC: list them, start and stop them, and add or remove one without typing commands. It comes only in the `with-Service` zip.

![RedisManager main window with four Redis services and the Details tab](https://raw.githubusercontent.com/wiki/pveiga2/redis-windows/images/redis-manager-main.png)

*Screenshots on this page come from a demo with made-up services on a server called APP-SERVER01.*

## At a glance

| You want to | Do this |
|-------------|---------|
| See every Redis service and whether Redis answers | Open RedisManager: the list updates every 3 seconds |
| Start, stop or restart a service | Select it, then **Start**, **Stop** or **Restart** (or right-click it) |
| Change when Windows starts it | **Start type** > Automatic, Automatic (delayed), Manual or Disabled |
| Add a new Redis service | **Add...** (Ctrl+N), fill in the form, **Install** |
| Remove a service | **Remove...** (Del). Its files are kept |
| Open its config, data, logs or redis-cli | **Open** > pick what you need |
| Find out why it stopped | The **Details** and **Recent events** tabs below the list |

## Start it

1. Extract the `with-Service` zip, and keep `RedisManager.exe` in that folder, next to `RedisService.exe` and `redis-server.exe`. Services it adds run from this folder.
2. Double-click `RedisManager.exe`.
3. Windows asks for administrator rights: click **Yes**. Installing and controlling services needs them.

Nothing needs to be installed first: it runs on the .NET Framework 4.6.2 or later, which is part of Windows 10 and Windows Server 2016 and later (see [Requirements and Security](Requirements-and-Security#requirements)).

## The service list

Each row is one Redis service:

| Column | What it shows |
|--------|---------------|
| Service | The Windows service name |
| Status | Running, Stopped, Stopped (failed), Starting, Stopping |
| Redis | Whether Redis answers a `PING` on its port: Responding, Responding (password) or Not responding |
| Port | The port Redis listens on |
| Start type | Automatic, Automatic (delayed), Manual or Disabled |
| Runs as | The service account, for example `NT SERVICE\Redis` |
| Wrapper | What runs Redis: RedisService, WinSW, redis-server (registered directly) or Other |
| Display name | The name shown in the Services console |

Services run by WinSW or by `redis-server.exe` directly are listed and can be started, stopped and removed. Other services with "redis" in their name or command line show as "Other".

## Buttons

| Button | What it does | Key |
|--------|--------------|-----|
| **Start** | Starts the selected service | |
| **Stop** | Asks first, because clients lose their connection. Redis saves its data as `redis.conf` says, then exits | |
| **Restart** | Stop, then start, after the same question | |
| **Start type** | When Windows starts the service | |
| **Add...** | Adds a new service (see below) | Ctrl+N |
| **Remove...** | Asks first, stops the service, then removes it from Windows. Config, data and log files are never deleted | Del |
| **Open** | Opens a file, folder or tool of the selected service (see below) | |
| **Refresh** | Reads the services again | F5 |
| **About** | Version and build details, the same as `RedisService.exe --version` | |

Actions run in the background with time limits, so the window never freezes, and only one runs at a time per service. Stop waits for Redis to save and exit (the service's shutdown timeout plus 30 seconds); Redis is never killed.

## Add a service

![The Add a Redis service dialog, filled in for Redis-Queue on port 6382](https://raw.githubusercontent.com/wiki/pveiga2/redis-windows/images/redis-manager-add.png)

1. Click **Add...**.
2. Fill in the form. Every field is checked as you type, and the dialog says what is wrong before you can install.
3. Look at **Command it runs**: the exact `RedisService.exe install` command. **Copy** puts it on the clipboard, for scripts.
4. Click **Install**. An Automatic service is started and checked right away; for a Manual one, tick **Start the service now** to start it too.

| Field | What it is | Checked |
|-------|-----------|---------|
| Service name | Windows service name, used by `sc.exe` and scripts | Must be free |
| Display name | Name in the Services console | Required |
| Port | TCP port Redis listens on | Not used by another Redis service; warns if something else listens on it |
| Config file | The `redis.conf` this service reads | Created as a copy of the `redis.conf` next to `RedisManager.exe` if it doesn't exist yet |
| Data folder | Where `dump.rdb` and append-only files go | Not the program folder |
| Log folder | RedisService log files and Redis output; empty for none | Not the program folder |
| Start type | Automatic, Automatic (delayed), Manual or Disabled | |
| Runs as | Its own virtual account `NT SERVICE\<name>` (recommended), Local Service, Network Service or Local System | Warns about Local System |

By default each service gets its own folder:

```text
%ProgramData%\Redis\<name>\
├── redis.conf   copy of the redis.conf next to RedisManager.exe
├── data\        dump.rdb and append-only files
└── logs\        log files
```

The copy means updating the program files never overwrites the service's settings.

```mermaid
flowchart LR
    A["Add... form"] --> B["Checks as you type"]
    B --> C["Shows the install command"]
    C --> D["Install runs<br/>RedisService.exe install"]
    D --> E["Virtual account, folder rights,<br/>restart on failure,<br/>Event Log source"]
    E --> F["Automatic service:<br/>started and checked"]
```

Because Add runs `RedisService.exe install`, a service added here is the same as one installed from the command line: see [RedisService](RedisService) and [Service Settings](Service-Settings).

## Open menu

| Item | Opens |
|------|-------|
| Config file | `redis.conf` in Notepad |
| Data folder, Log folder, Program folder | The folder in Explorer |
| Redis log file | Redis's own log in Notepad (when `logfile` is set) |
| redis-cli | A command prompt connected to the service. A password from `redis.conf` is passed in `REDISCLI_AUTH`, not on the command line |
| Event Viewer: Redis events | Event Viewer, filtered to the source "Redis" |
| Services console | Windows' Services window |

## Details and Recent events

Below the list, two tabs show more about the selected service.

- **Details** (in the first screenshot): status, whether Redis answers, start type, account, wrapper, port, config file, data and log folders, program folder and the full command line. If something looks wrong, a note in orange says what.
- **Recent events:** the latest Event Log entries of the service, from the source "Redis" (written by `RedisService.exe`) and from the Service Control Manager. The [Event Log IDs](Service-Settings#event-log) say what each one means.

![The Recent events tab of Redis-Cache, with a crash, the restart and a clean stop](https://raw.githubusercontent.com/wiki/pveiga2/redis-windows/images/redis-manager-events.png)

## Why .NET Framework and not .NET 10

RedisManager is about 190 KB and needs nothing installed, because the .NET Framework 4.6.2 is part of Windows. A .NET 10 Windows Forms program would carry over 100 MB of runtime, because Windows Forms can't be trimmed.
