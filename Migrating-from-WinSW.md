RedisService covers the WinSW settings a typical Redis service uses. To move a WinSW service over, stop and uninstall it with WinSW (`<wrapper>.exe stop` and `<wrapper>.exe uninstall`), then install RedisService from the folder that holds redis-server.exe:

| WinSW XML | RedisService install option |
|-----------|-----------------------------|
| `<id>`, `<name>`, `<description>` | `--service-name`, `--display-name`, `--description` |
| `<executable>redis-server.exe</executable>` | not needed: RedisService starts redis-server.exe from its own folder |
| `<startargument>redis.conf</startargument>` | `-c redis.conf` |
| `<workingdirectory>%BASE%</workingdirectory>` | always the program folder |
| `<serviceaccount>` `NT AUTHORITY\LocalService` | `--account LocalService` (or leave it out for the more isolated virtual account) |
| `<startmode>Automatic</startmode>` + `<delayedAutoStart>true</delayedAutoStart>` | `--start-mode delayed-auto` |
| `<onfailure action="restart" delay="2 min"/>` `<onfailure action="restart" delay="5 min"/>` | `--restart-delays 120,300` |
| `<resetfailure>` (default 1 day) | fixed at 1 day |
| `<stoptimeout>` (default 15 s, then kill) | `--shutdown-timeout` (default 60 s). RedisService sends `SHUTDOWN` with redis-cli so Redis saves before it exits; SHUTDOWN must not be renamed away in redis.conf |
| `<logpath>`, `<logmode>`, `<sizeThreshold>`, `<keepFiles>` | `--log-dir`, `--log-mode`, `--log-size`, `--log-keep` |
| `<priority>normal`, `<hidewindow>true`, `<interactive>false` | always so |

For example, for a WinSW service with id `redis`, LocalService, delayed start, restarts after 2 and 5 minutes and `roll` logs in `..\logs`:

```cmd
cd C:\redis\bin
RedisService.exe install --service-name redis --display-name redis -c redis.conf ^
  --account LocalService --start-mode delayed-auto --restart-delays 120,300 ^
  --log-dir ..\logs --log-mode roll
```

WinSW names its log files after the wrapper executable (`myservice.out.log` for `myservice.exe`), RedisService after the service name. Add `--log-name myservice` to keep the old file names for tools that watch them.

WinSW's `roll-by-time` and `roll-by-size-time` log modes, `<env>`, `<depend>`, `<download>` and extensions are not supported.

What each setting does is described in [Service Settings](Service-Settings).
