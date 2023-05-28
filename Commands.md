## Available commands
- `start`, `list`, `status`, `attach`, `log`, `send`, `signal`, `stop`, `kill`

### Start

With `start` you can launch an application by passing the file path to your executable, optionally give it a custom name with `-n` (defaults to the file name), you can pass an interpreter with `-i`, for example, if you have a python project you can pass `-i python3`.Interpreter arguments can be added using `--interpreter-args "-Xms2G -Xmx2G"`. Arguments can be added using `-a`. Profiles can be passed with `-p <name/path>`, arguments will overwrite profile options.

> As an example, a command to start a Minecraft server would look like this: `cres start ./server.jar -i java --interpreter-args "-Xms2G -Xmx2G" -a "--nogui" -n fabric-server`.

> Profiles can be made to turn the above command to just: `cres start -p fabric-server`.

## List

`list` the running applications.

## Status

`status` prints information about an application.

## Attach

`attach` to an application, which let's you watch logs in realtime and send commands.

## Log

`log` prints an application's log file, you can specify the amount of lines with `-l` (defaults to 200). You can watch the file by adding `-f` flag, which will print new lines as they are added to the file.

## Send

`send` a command to the provided application.

## Signal, Stop, Kill

`kill` (SIGKILL), `stop` (SIGTERM) or `signal <app> <sig>` to send a signal to an application.