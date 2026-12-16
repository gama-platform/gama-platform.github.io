---
title: "Headless Server"
---


This page covers headless startup and the WebSocket protocol shared by both server modes. To control the current experiment in the graphical application, see [GAMA Server in the desktop GUI](DesktopServer).

### Headless command-line help and server options

Run `gama-headless.bat -help` on Windows or `./gama-headless.sh -help` on Linux/macOS to print the local command-line options. Running either launcher with no arguments prints the same help. These are process-startup options, not WebSocket requests:

| Option | Purpose |
|---|---|
| `-m <memory>` | Set the maximum memory (for example, `2048m`). |
| `-ws <path>` | Use the specified workspace. |
| `-c`, `-v`, `-p` | Enable the XML parameter console, verbose mode, or external-framework pipeline. |
| `-hpc <cores>` | Set the number of cores available for experimentation. |
| `-steps <count>` | Set the number of steps to run. |
| `-socket <port>` | Start an unencrypted WebSocket server. |
| `-ssocket <port>` | Start a secure WebSocket server. |
| `-jks <path> -spwd <password> -kpwd <password>` | Configure the secure server's keystore and passwords. |
| `-ping_interval <ms>` | Set the server ping interval; `-1` disables pings. |
| `-no-delay` | Disable delayed WebSocket message sending. |
| `-server-log`, `-no-server-log` | Enable or disable exchange logging for this launch. Disable takes precedence. |
| `-server-log-directory <path>` | Select the exchange-log directory; this does not enable logging. |

There is no WebSocket `help` command: a connected client cannot query a server for its launch options. The client protocol operates after startup and is documented below, including the `load` options, experiment commands, status subscriptions and server-log control. Plug-ins may contribute additional commands, so the command set can vary by installation.

The `.gamx` (playable model) and `.gamp` (project archive) commands are listed in the same help:
`-package <source> <output.gamx|output.gamp>` generates an archive, `-validate-package <archive>` checks it,
and `-run-package <archive> [-experiment <name>] [-model <Project/model.gaml>] [-until-cycle <N>] [-output <dir>]`
runs one of its experiments, until cycle N or until it stops. Plugins carried by the archive, or given with
`-plugin <file.jar>`, are only installed for the duration of the command.

For legacy `-xml <experiment> <model.gaml> <parameters.xml>` generation and
`-gaml <experiment> <model.gaml> <output-directory>` execution, experiment names are case-sensitive.
An unknown name produces an error identifying the requested experiment and model, lists the available
non-batch experiments, and exits with a nonzero status. Batch experiments use `-batch` instead.

## Start a headless server

From the GAMA installation, start `gama-headless.sh` on Linux or macOS, or `gama-headless.bat` on Windows, with `-socket` and the port to listen on:

```sh
./gama-headless.sh -socket 1000
```

```bat
gama-headless.bat -socket 1000
```

Use `-ssocket` to start a secure WebSocket server. Run the launcher with `-help` to see the startup options supported by that installation. These options configure the server process; WebSocket commands are described below.

## Default WebSocket commands

The default protocol accepts the commands below. Each request is a JSON object whose `type` field contains the command name. Experiment-scoped requests use the `exp_id` returned by `load` in headless mode; the desktop server addresses its single current experiment. Plug-ins can add commands, so installations may expose more than this default set.

| Command | Purpose |
|---|---|
| `load` | Compile a model and start a named experiment. Parameters, stop condition and message-forwarding options are described in [The `load` request](#the-load-request). |
| `play`, `pause`, `step`, `back`, `stepBack`, `stop`, `reload` | Control an experiment. See [Experiment control commands](#experiment-control-commands) for fields, defaults and failure responses. |
| `expression`, `evaluate` | Evaluate a GAML expression in the experiment context; the two names are aliases. An expression beginning with `?` returns keyword documentation. See [Expression evaluation](#expression-and-evaluate). |
| `validate` | Check a GAML expression supplied in `expr`; optional Boolean `syntax` selects syntax-only validation. See [Validate](#validate). |
| `ask` | Call an action on the experiment agent or a referenced agent, with optional JSON `args`. See [Calling agent actions](#calling-agent-actions-with-ask). |
| `describe` | Compile a server-side model file and return its experiment, species, variable and action metadata. See [Describe](#describe). |
| `upload`, `download` | Write UTF-8 text to, or read UTF-8 text from, a path on the server machine. See [Upload and download](#upload-and-download). |
| `simulation_status_request` | Return the current experiment lifecycle state; see [`simulation_status_request`](#simulation_status_request). |
| `simulation_status_subscribe`, `simulation_status_unsubscribe` | Subscribe or unsubscribe the requesting connection to lifecycle notifications (`SimulationStatus`); any connection can follow an experiment. See [`simulation_status_subscribe`](#simulation_status_subscribe) and [`simulation_status_unsubscribe`](#simulation_status_unsubscribe). |
| `platform_status_subscribe`, `platform_status_unsubscribe` | Enable or disable forwarding of status-bar messages to the connection that loaded the experiment; see [`platform_status_subscribe` and `platform_status_unsubscribe`](#platform_status_subscribe-and-platform_status_unsubscribe). |
| `get_preferences`, `set_preference` | Read or change remotely exposed platform preferences; see [`get_preferences`](#get_preferences) and [`set_preference`](#set_preference). |
| `server_log` | Toggle exchange logging for the running server; see [Enable or disable logging over WebSocket](#enable-or-disable-logging-over-websocket). |
| `exit` | Exit the GAMA server process. Use this only when shutting down that process is intended. |

### Response format and errors

A command response has the form `{"type":"...","content":...,"command":{...}}`. The `command` member echoes
the request fields (the internal `server` field, when present, is omitted). A command whose result is JSON returns
that value as JSON in `content`; it is not wrapped in a JSON string. Most commands return
`CommandExecutedSuccessfully` with empty `content` when they succeed. See each command below for exceptions.

| Response type | Meaning |
|---|---|
| `MalformedRequest` | A required field is missing or a field has an invalid representation. |
| `UnableToExecuteRequest` | The request is understood but cannot be completed in the current state, or a resource, action, model, or expression cannot be used. |
| `RuntimeError` | A GAML initialization or execution error was raised while handling a command. |
| `GamaServerError` | An unexpected server-side error occurred; an unknown command name also uses this response. |
| `SimulationError` | An asynchronous simulation error, independent of the response to the command that started the work. |

Asynchronous messages have `type` and `content`, and may include `exp_id`; they do not contain `command`. They include
experiment lifecycle and output notifications such as `SimulationStatus`, `SimulationEnded`, `SimulationOutput`,
and `SimulationDebug`. Install a message handler before sending requests because initialization output can precede
the `load` response.

### Experiment control commands

In headless mode, these commands require the `exp_id` returned by `load` and can address only an experiment owned
by the requesting WebSocket connection. A missing `exp_id` returns `MalformedRequest`; an unknown, closed, or
inaccessible experiment returns `UnableToExecuteRequest`. In desktop GUI mode, `exp_id` is optional and commands
address GAMA's single current experiment; when no live experiment is available, the command returns
`UnableToExecuteRequest` unless noted otherwise below.

#### `play`

```json
{"type":"play","exp_id":"exp","sync":false}
```

| Field | Default | Meaning |
|---|---|---|
| `exp_id` | Required in headless mode; optional in GUI mode | Experiment to start. |
| `sync` | `false` | In headless mode, wait for completion only when this is true and either the request has a non-empty `until` field or the experiment is a batch experiment. GUI mode does not use this field to defer the reply. |
| `until` | No effect on the stop condition | In headless mode, a non-empty value marks this play request for deferred completion when `sync` is true. Set the actual stop condition on `load.until` or in the model. |

Success returns `CommandExecutedSuccessfully`. Headless mode reports `UnableToExecuteRequest` if the controller cannot
start. GUI mode reports it when no experiment is loaded, the simulation has ended, or the controller is full. In GUI
mode, the reply acknowledges the start request; use the asynchronous `SimulationEnded` message to detect completion.

#### `pause`

```json
{"type":"pause","exp_id":"exp"}
```

| Field | Default | Meaning |
|---|---|---|
| `exp_id` | Required in headless mode; optional in GUI mode | Experiment to pause. |

Success returns `CommandExecutedSuccessfully` with empty `content`. If the controller cannot pause the experiment,
the server returns `UnableToExecuteRequest`.

#### `step`

```json
{"type":"step","exp_id":"exp","nb_step":1,"sync":false}
```

| Field | Default | Meaning |
|---|---|---|
| `exp_id` | Required in headless mode; optional in GUI mode | Experiment to advance. |
| `nb_step` | `1` | Number of simulation steps to request. An integer is expected. |
| `sync` | `false` | Wait for the requested step operation before returning when true. |

Success returns `CommandExecutedSuccessfully` with empty `content`. If the simulation has ended or the controller
cannot accept the operation, the response is `UnableToExecuteRequest`. A runtime error raised during a synchronous
step is returned as `RuntimeError`. A non-integer `nb_step` is rejected as a server-side command error.

#### `back` and `stepBack`

The two command names are aliases:

```json
{"type":"back","exp_id":"exp","nb_step":1,"sync":false}
```

| Field | Default | Meaning |
|---|---|---|
| `exp_id` | Required in headless mode; optional in GUI mode | Experiment whose recorded state to restore. |
| `nb_step` | `1` | Number of recorded steps to go back. An integer is expected. |
| `sync` | `false` | Wait for the operation before returning when true. |

The experiment must declare `record: true` and have a previous recorded state. Success returns
`CommandExecutedSuccessfully` with empty `content`; otherwise the command returns `UnableToExecuteRequest`. A
non-integer `nb_step` is reported as a server-side command error.

#### `stop`

```json
{"type":"stop","exp_id":"exp"}
```

| Field | Default | Meaning |
|---|---|---|
| `exp_id` | Required in headless mode; not used in GUI mode | Headless mode closes the addressed experiment. GUI mode closes the current GAMA experiments. |

Success returns `CommandExecutedSuccessfully` with empty `content`. Headless mode can return
`UnableToExecuteRequest` when the experiment cannot be resolved and `GamaServerError` if closing it throws an
unexpected error. Stop closes the experiment; it does not shut down the server. Discard the old headless `exp_id`
and use `load` to create another experiment.

#### `reload`

```json
{"type":"reload","exp_id":"exp","parameters":{"var1":42},"until":"completed >= 10","seed":7}
```

| Field | Default | Meaning |
|---|---|---|
| `exp_id` | Required in headless mode; optional in GUI mode | Experiment to initialize again. |
| `parameters` | Keep current parameter values | Optional overrides, using the same object or array forms as [`load`](#the-load-request). |
| `until` | No override; an omitted or empty value clears the existing client stop-condition override | Boolean GAML stop-condition expression. |
| `seed` | New engine-generated seed | Finite numeric seed for the next run. |

Success returns `CommandExecutedSuccessfully` with empty `content`; keep the same `exp_id`. Invalid parameter or seed
values return `MalformedRequest`. An initialization error returns `RuntimeError`; a controller that cannot reload
returns `UnableToExecuteRequest`. Message-forwarding options from the original load are retained. In headless mode,
a running experiment is paused and the current cycle is allowed to finish before reinitialization; a paused experiment
remains paused.

### Expression and model commands

#### `expression` and `evaluate`

These names are aliases. Evaluate an expression in the current experiment context:

```json
{"type":"expression","exp_id":"exp","expr":"agents count"}
```

| Field | Default | Meaning |
|---|---|---|
| `exp_id` | Required in headless mode; optional in GUI mode | Experiment context in which to evaluate the expression. |
| `expr` | Required | GAML expression, trimmed before evaluation. If it begins with `?`, the remainder is looked up as a GAML keyword or operator and its documentation is returned. |

On success, `content` contains the evaluated value as JSON. Missing `expr` returns `MalformedRequest`. An expression
that cannot be compiled or evaluated, or produces no result, returns `UnableToExecuteRequest`; its `content` contains
the evaluation error text. The command does not modify the model source file.

#### `validate`

Validate GAML text without loading an experiment:

```json
{"type":"validate","expr":"int total <- 1 + 2;","syntax":false}
```

| Field | Default | Meaning |
|---|---|---|
| `expr` | Required | GAML text to validate. An empty or whitespace-only string succeeds. |
| `syntax` | `false` | JSON boolean. `false` performs syntax and semantic validation; `true` requests syntax-only validation. |

Success returns `CommandExecutedSuccessfully` with empty `content`. Missing `expr` returns `MalformedRequest`.
Compilation errors return `UnableToExecuteRequest`; `content` is a JSON compilation-error report. A non-boolean
`syntax` value is treated as `false`; send a JSON boolean to make the selected mode explicit.

#### `describe`

Compile a model file on the server and return its metadata. This command does not require a loaded experiment:

```json
{"type":"describe","model":"/path/to/model.gaml","experiments":true,"speciesNames":true,"speciesVariables":true,"speciesActions":true}
```

| Field | Default | Meaning |
|---|---|---|
| `model` | Required | Path to a GAML model file on the server machine. |
| `experiments` | `true` | Include experiment names and parameter metadata. |
| `speciesNames` | `true` | Include species entries. This is also forced on when either species variables or actions are requested. |
| `speciesVariables` | `true` | Include each species' variable names and GAML types. |
| `speciesActions` | `true` | Include each species' action names, parameter names and types, and return type. |

Success returns a JSON object with `name` and `path`, and the requested `experiments` and `species` arrays. Experiment
entries contain `name`, `mode`, `virtual` and `parameters` (`name`, `description`, and `type`). `mode` is the
experiment mode, such as `gui`, `batch` or `test`; it defaults to `gui` when omitted in the model. `virtual` is
`true` for abstract experiments, including those declared `virtual: true` or containing or inheriting unimplemented
virtual actions; a concrete child is `false`. Clients can filter for `virtual: false` and supported modes.
Species entries contain `name`, and may
contain `variables` (`name`, `type`) and `actions` (`name`, `parameters`, `type`). Missing `model` returns
`MalformedRequest`; a missing path, non-GAML file, I/O problem, or compilation failure returns
`UnableToExecuteRequest`. Supply the flags as JSON booleans; invalid representations can produce `GamaServerError`.

#### `upload` and `download`

These commands access the filesystem of the computer running GAMA. They transfer UTF-8 text; they are not binary-file
transfer commands.

Upload text to a server-side path (an existing file is overwritten):

```json
{"type":"upload","file":"/path/on/server/output.txt","content":"text to write"}
```

Download text from a server-side path:

```json
{"type":"download","file":"/path/on/server/output.txt"}
```

| Field | Default | Meaning |
|---|---|---|
| `file` | Required | Server-side filesystem path. |
| `content` | Required for `upload`; unused by `download` | Text to write as UTF-8. |

`upload` creates or truncates the target file but does not create missing parent directories. It returns
`CommandExecutedSuccessfully` with empty `content`; missing fields return `MalformedRequest`, and filesystem errors
return `UnableToExecuteRequest` with the underlying error text. `download` returns the file text in `content`; line
endings are normalized to `\n` and a final line ending is not preserved. A missing `file` returns `MalformedRequest`;
read failures return `UnableToExecuteRequest`.

#### `exit`

```json
{"type":"exit"}
```

This command takes no additional fields and terminates the entire GAMA server process (and the desktop application
when sent to its embedded server). The implementation exits before the socket can reliably deliver its nominal
success response. Expect the WebSocket connection and server process to close; send this only when shutting down that
process is intended.

File transfer, model loading, expression evaluation, and preference changes act on the server machine or running GAMA instance. Make the endpoint available only to trusted clients. The protocol does not provide authentication or restrict a connected client to read-only operations.

## Enable the desktop server

See the [desktop server setup guide](DesktopServer#enable-the-desktop-server) for startup preferences, the port, the Server Console, and messages specific to the GUI.

## Platform preference commands

GUI and headless servers accept these commands without loading an experiment. They operate on GAML-accessible preferences registered in the running installation, including plug-in preferences. Internal preferences that are not exposed in GAML cannot be read or changed through these commands.

### `get_preferences`

Read selected preferences, or omit `names` to discover all remotely exposed preferences:

```json
{"type":"get_preferences","names":["pref_experiment_ask_closing"]}
```

The `CommandExecutedSuccessfully` response's `content` is an object keyed by preference name. Each entry contains
`value`, `type`, `description`, `restart_required`, `min`, `max`, and `among`. Unspecified constraints are `null`.
An empty `names` array selects nothing; unknown or unexposed names cause the entire read to fail.

### `set_preference`

To suppress the GUI's experiment-replacement confirmation, send this command and **wait for its successful response
before sending `load`**:

```json
{"type":"set_preference","name":"pref_experiment_ask_closing","value":false}
```

Changes are runtime-only by default. Add `"persist":true` to save the value for subsequent launches. The response's
`content` contains the same metadata as a read, plus `name` and `persisted` (whether persistence was requested and
completed). `restart_required` means the new value is stored but may not take effect until GAMA restarts; the command
never restarts GAMA automatically. Setting the current value is harmless and can still explicitly persist it.

Values use the following JSON representations, both when reading and writing:

| Preference type | JSON value |
|---|---|
| `bool` | Boolean, not `"true"` / `"false"` strings. |
| `int` | Integral number in the signed 32-bit range. |
| `float` | Finite number. |
| `string` | String, including for enumerated string preferences. |
| `rgb` (color) | `[red, green, blue, alpha]`, integer components in `0..255`; writes also accept three components (alpha defaults to `255`). |
| `font` | `{"name":"Helvetica","style":0,"size":12}`; style `0..3` (plain, bold, italic, bold italic), positive integer size. |
| `point` | `[x,y,z]`; writes also accept `[x,y]` with `z=0`. |
| `date` | ISO date/time string. |
| `file` | Non-empty server-side path string. |

Missing fields, null values, incorrect types, unsupported write types, unknown keys, and values outside declared ranges
or allowed choices return `MalformedRequest`. Listener vetoes or update/persistence failures return
`UnableToExecuteRequest`. Persistence or listener failures can occur after an in-memory change; read the preference
again to determine its effective value. Changes use normal preference listeners, on the GUI thread when applicable.

**Preferences are global to the running GAMA instance**, not to an experiment or connection. They affect the desktop
user and other clients and are not restored on disconnect. Only trusted clients should access the server: GAML
visibility is not an authorization mechanism, and any connected client can modify exposed preferences.
There are no batch writes or preference-change subscriptions.

## Server exchange logs

**Exchange logging is off by default**, in both GUI and headless modes, including secure (`wss://`) headless servers. When enabled, each server run creates a separate UTF-8 JSON Lines file in **`~/.gama/server-logs/`**, outside the temporary headless workspace. The startup console prints its absolute path, for example:

```text
GAMA server exchange log: /home/alice/.gama/server-logs/server-1000-123456789.jsonl
```

The log records every received and sent WebSocket frame, including malformed JSON requests, command replies, asynchronous simulation output/errors, broadcasts (one record per recipient), binary data, fragmented messages, and ping/pong/close frames. Logging happens below command processing, so messages rejected or consumed by listeners are also captured. It does not enable simulation output that a client has chosen not to receive.

### Enable logging or change its directory

For the GUI, see [desktop exchange logs](DesktopServer#exchange-logs). In headless mode, use launch-only options:

```sh
./gama-headless.sh -socket 1000 -server-log
./gama-headless.sh -socket 1000 -server-log -server-log-directory "/path/to/server logs"
./gama-headless.sh -socket 1000 -no-server-log
```

On Windows, use the same options with `gama-headless.bat`. These options also work with `-ssocket` secure servers and do **not** modify saved preferences.

| Headless option | Effect for this launch |
|---|---|
| `-server-log` | Enable exchange logging. |
| `-no-server-log` | Disable exchange logging, even if `-server-log` is also present. |
| `-server-log-directory <path>` | Override the output directory; does not itself enable logging. Quote paths containing spaces. |

Launch options take precedence over JVM properties, which take precedence over saved preferences. With no launch overrides, the existing settings are retained. For either mode, the optional JVM properties remain available: `-Dgama.server.log=true`, `-Dgama.server.log=false`, and `-Dgama.server.log.directory=/absolute/path/to/logs`.

These precedence rules determine startup behavior. A subsequent GUI preference change or remote command overrides the running state immediately.

### Enable or disable logging over WebSocket

In GUI or headless mode, send a **`server_log`** command to toggle logging immediately, without restarting or loading an experiment:

```json
{"type":"server_log","enabled":true}
```

To disable it:

```json
{"type":"server_log","enabled":false}
```

`enabled` is required and must be a JSON boolean, not a string. A successful response has type `CommandExecutedSuccessfully` and `content` containing `enabled` and `log_file` (the absolute server-side path, or `null` if no log file has been created). Invalid requests return `MalformedRequest`; file creation/write failures return `UnableToExecuteRequest`.

This changes logging **for the whole running server, including all connected clients**, not only the requesting connection. Any connected client can toggle it; use this only with trusted clients. It overrides the current launch setting but does not change JVM properties or saved preferences. The next server launch uses its normal configuration again. The output directory remains the one configured locally; this command cannot select an arbitrary remote file path.

Enabling starts recording subsequent traffic, including the enable response; earlier exchanges cannot be recovered. Disabling records the request and a `logging_disabled` boundary, then closes the file before replying, so the disable response is not recorded. Re-enabling appends to the same run's file with a `logging_enabled` boundary and continuing sequence numbers. Repeating the current setting is harmless. A connection opened while logging was off has no earlier `connection_opened` record, but its subsequent frames still include its socket ID and remote address.

### Log format and troubleshooting

Each line is a JSON object with a UTC `timestamp`, an increasing per-run `sequence`, and an `event`. The `server_started` record includes the listening port and GAMA version; connection-open/close records identify the socket and remote address. Frame records also include:

| Field | Meaning |
|---|---|
| `socket_id`, `remote_address` | Connection identity, allowing concurrent clients to be distinguished. |
| `direction` | `received` (client to server) or `sent` (server to client). |
| `opcode`, `fin` | WebSocket frame type and whether it is the final fragment. |
| `encoding`, `payload` | Complete, untruncated payload: `utf-8` text for complete text frames, or lossless `base64` for binary, control, and fragmented frames. |

For example, a frame may be recorded as:

```json
{"timestamp":"2026-10-24T04:42:00Z","sequence":3,"event":"frame","socket_id":"12345","remote_address":"/127.0.0.1:54321","direction":"received","opcode":"TEXT","fin":true,"encoding":"utf-8","payload":"{\"type\":\"play\",\"exp_id\":\"exp\"}"}
```

Text is JSON-escaped, so even payloads containing newlines occupy one log line. For a fragmented message, concatenate the decoded payloads from its initial `TEXT`/`BINARY` frame and subsequent `CONTINUOUS` frames on the same socket until `fin` is `true`; control frames can occur between fragments. HTTP upgrade handshakes and TLS traffic are not logged. `sent` means submitted for WebSocket serialization, not proof that the client received it.

Records are serialized across threads and flushed after every write, allowing inspection while the server is running. This adds disk I/O to message handling. Shutdown while logging is enabled closes the file with a `server_stopped` record; that record is absent if logging was disabled or the process crashed. If the configuration is invalid, the directory cannot be created, or a write fails (for example, disk full), an explicit **`GAMA server exchange logging unavailable`** error is printed to stderr. The server continues handling clients, but recording stops. After fixing the cause, a `server_log` enable command can retry.

**Treat these files as sensitive:** they contain complete messages without redaction, including model paths, parameter values, executed expressions, outputs, and any credentials or personal data present in payloads. TLS does not protect the local log. Review/redact a copy before attaching it to a bug report. Files are not rotated or automatically deleted: monitor disk usage, archive/remove old runs yourself, or disable logging when it is not appropriate. When reporting a server problem, include the relevant run's log together with the model and reproduction steps.

## Calling agent actions with `ask`

The `agent` field is an **agent reference**, not a GAML expression. For example:

```json
{"type":"ask","exp_id":"exp","agent":"simulation[0].boids[12]","action":"say_hello","args":{"the_value":12}}
```

Use the reference returned when an agent is serialized by the server. References start at the simulation
and can include nested populations. `one_of(boids)` is not a reference; evaluate it with an `expression`
request first to obtain an agent reference, then use that reference in `ask`. Omit `agent` to call an
action on the experiment agent.

`action` must be a non-empty string. `args` accepts a JSON object or, for compatibility with existing
clients, a string containing a JSON object (for example, `"args":"{\"the_value\":12}"`).
Omitting `args` supplies no arguments. Malformed references or arguments return `MalformedRequest`;
missing/dead agents and unknown actions return `UnableToExecuteRequest`. Resolving an `ask` target
does not create missing agents.

## The `load` request

```json
{
  "type": "load",
  "model": "/absolute/path/to/server_load.gaml",
  "experiment": "exp",
  "parameters": { "var1": 42 },
  "until": "completed >= 10",
  "console": true,
  "simulation_status": true,
  "platform_status": false,
  "dialog": false,
  "runtime": true
}
```

| Field | Default | Meaning |
|---|---|---|
| `model` | Required | Path to a `.gaml` file on the machine running GAMA, not on the client. Absolute paths are recommended. |
| `experiment` | Required | Name of an experiment declared in the model. |
| `parameters` | No overrides | Either an object mapping parameter names to values (for example, `{ "var1": 42 }`) or the legacy array of `{ "name": "...", "value": ... }` objects. Names can be parameter titles (such as `"param"`) or variable names (such as `"var1"`). In the array form, `type` is optional; `"int"` and `"float"` also accept numeric strings. |
| `seed` | `0` (request a new engine-generated seed) | Finite numeric seed for the experiment. Supply a number to make the initialization use that seed. |
| `until` | No client override | Boolean GAML expression evaluated in the simulation scope. If omitted, the model's experiment stop condition is retained. |
| `console` | `true` | Forward console output (`SimulationOutput` and `SimulationDebug`). The global **Send console outputs to clients** preference must also be enabled. |
| `simulation_status` | `true` | Send lifecycle notifications (`SimulationStatus`) to this connection; see [Experiment lifecycle status](#experiment-lifecycle-status-simulationstatus) and [`simulation_status_subscribe`](#simulation_status_subscribe). |
| `platform_status` | `false` | Forward status-bar messages (`SimulationStatusInform`, `SimulationStatusError`, `SimulationStatusNeutral`); see [Status-bar messages](#status-bar-messages). |
| `dialog` | `false` | Forward information/error dialog messages (`SimulationDialog`, `SimulationErrorDialog`). This does not remotely answer interactive questions. |
| `runtime` | `true` | Forward asynchronous runtime errors (`SimulationError`). Command failures are still returned when this is `false`. |

Parameter values are applied **before the simulation's `global init` executes**, so initialization and the parameter view use the supplied values immediately. Parameters omitted from the request keep their model defaults.

Model paths can contain spaces in both file and directory names, including on macOS. Send the plain filesystem path
(for example, `"/Users/alice/My models/Model with spaces.gaml"`), not a URL-encoded or shell-escaped path.
In the HTML connector's path field, omit the JSON quotes and click the checkmark to apply the model and experiment.

Missing `model` or `experiment`, malformed parameter entries, or a non-finite `seed` return `MalformedRequest`.
Missing model files, a file that is not GAML, an unknown experiment name, or a compilation failure return
`UnableToExecuteRequest`; an error while initializing the experiment can return `RuntimeError`. The error `content`
may contain a compilation report as JSON.

Forwarding settings are associated with the experiment and its requesting connection, including during initialization and reload. In GUI mode they only control the extra WebSocket messages: they do **not** hide the local console, status bar, dialogs or errors. Local modal dialogs may still require a desktop user's response.

> **Legacy option:** `status` is accepted as a deprecated alias for `simulation_status`, only when `simulation_status` is unset. It no longer controls status-bar messages. Use `platform_status` for status-bar forwarding at load time or the [`platform_status_subscribe` and `platform_status_unsubscribe`](#platform_status_subscribe-and-platform_status_unsubscribe) commands after loading. See [Migrating from 2025-06](Migrating-from-2025-06).

### `simulation_status_subscribe`

Subscribe the requesting connection to the lifecycle notifications (`SimulationStatus`) of an experiment:

```json
{"type":"simulation_status_subscribe","exp_id":"exp"}
```

Any connection can subscribe, so several clients can follow the same experiment without a middleware. For the
connection that loaded the experiment, this sets the value initially given by the `simulation_status` load option; another
connection is added to the experiment's subscribers. A successful command returns `CommandExecutedSuccessfully` with
`content` set to `{"simulation_status":true}`. Subscribing does not replay the current state; send
[`simulation_status_request`](#simulation_status_request) to obtain it.

Subscribers that did not load the experiment only receive `SimulationStatus` messages. Console, status-bar, dialog
and error messages, as well as `SimulationEnded`, are still sent only to the connection that loaded the experiment.
Closed connections are removed from the subscribers automatically.

| Field | Meaning |
|---|---|
| `exp_id` | Required in headless mode; optional in GUI mode, where the server has a single current experiment. |
| `socket_id` | Headless mode only, for a connection that did not load the experiment: the identifier received by the loading connection in its `ConnectionSuccessful` message. Headless experiments are registered per connection. |

```json
{"type":"simulation_status_subscribe","exp_id":"exp","socket_id":"12345"}
```

A missing `exp_id` in headless mode returns `MalformedRequest`; an unknown experiment, or one that was not loaded
through the server, returns `UnableToExecuteRequest`.

### `simulation_status_unsubscribe`

Stop sending lifecycle notifications to the requesting connection:

```json
{"type":"simulation_status_unsubscribe","exp_id":"exp"}
```

A successful command returns `CommandExecutedSuccessfully` with `content` set to `{"simulation_status":false}`. Only the
requesting connection is affected: other subscribers, including the connection that loaded the experiment, keep their
own subscription. A client that unsubscribed can still use `simulation_status_request`. Fields and errors are the same
as for `simulation_status_subscribe`.

### `simulation_status_request`

Request a snapshot of the current lifecycle state:

```json
{"type":"simulation_status_request","exp_id":"exp"}
```

The server replies with a `SimulationStatus` message which, unlike lifecycle notifications, echoes the request in
`command` so that clients can match it with their request, for example
`{"type":"SimulationStatus","content":"PAUSED","exp_id":"exp","command":{"type":"simulation_status_request","exp_id":"exp"}}`. The request works whatever the subscriptions of the
requesting connection. Fields and errors are the same as for `simulation_status_subscribe`.

### `platform_status_subscribe` and `platform_status_unsubscribe`

Enable or disable the forwarding of [status-bar messages](#status-bar-messages) without reloading the experiment:

```json
{"type":"platform_status_subscribe","exp_id":"exp"}
{"type":"platform_status_unsubscribe","exp_id":"exp"}
```

A successful command returns `CommandExecutedSuccessfully` with `content` set to `{"platform_status":true}` or
`{"platform_status":false}`. Only the connection that loaded the experiment can change this setting; other connections
receive `UnableToExecuteRequest`. These commands do not affect local GUI status output nor lifecycle `SimulationStatus`
notifications. The request field is `exp_id` (required in headless mode and optional in GUI mode).

While a simulation is running, all subscription and request commands are synchronized with execution and processed at
an experiment step boundary.

### Experiment lifecycle status (`SimulationStatus`)

`SimulationStatus` reports the execution state of an experiment. It is a lifecycle notification, not text from the
GAMA status bar. The server sends it in both GUI and headless modes when the experiment-state listener receives an
update, to the connection that loaded the experiment unless it set `status` to `false` or unsubscribed, and to every
other connection subscribed with `simulation_status_subscribe`. The load process can temporarily defer these updates so the client receives the `load` response, including
its `exp_id`, before the deferred lifecycle state.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 220
    nodeSpacing: 22
    rankSpacing: 28
    padding: 10
    diagramPadding: 8
  look: classic
  fontFamily: "system-ui, sans-serif"
  theme: base
  themeVariables:
    fontFamily: "system-ui, sans-serif"
    fontSize: "14px"
    primaryColor: "#dbeafe"
    primaryTextColor: "#172b4d"
    primaryBorderColor: "#2563a6"
    lineColor: "#526780"
    secondaryColor: "#dcfce7"
    secondaryTextColor: "#14532d"
    secondaryBorderColor: "#39805a"
    tertiaryColor: "#fff1cc"
    tertiaryTextColor: "#713f12"
    tertiaryBorderColor: "#a66b16"
    clusterBkg: "#f1f5f9"
    clusterBorder: "#94a3b8"
    edgeLabelBackground: "#ffffff"
    actorBkg: "#dbeafe"
    actorBorder: "#2563a6"
    actorTextColor: "#172b4d"
    actorLineColor: "#94a3b8"
    signalColor: "#526780"
    signalTextColor: "#172b4d"
    activationBkgColor: "#dcfce7"
    activationBorderColor: "#39805a"
---
flowchart TD
    open["load / open experiment"] --> initializing["NOTREADY"]
    initializing --> initialized["Initialization complete"]
    initialized -->|autorun| running["RUNNING"]
    initialized -->|manual start| paused["PAUSED"]
    paused -->|play| running
    running -->|pause| paused
    paused -->|step back| paused
    running -->|reload| initializing
    paused -->|reload| initializing
    initializing -->|resumed / autorun| running
    initializing -->|remains paused| paused
    running -. "stop condition / SimulationEnded" .-> ended["Run complete<br/>Experiment remains open"]
    paused -. "final step / SimulationEnded" .-> ended
    ended -->|stop / close| closed
    paused -->|stop / close| closed["NONE"]
    running -->|stop / close| closed
  classDef result fill:#dcfce7,stroke:#39805a,color:#14532d
  class running result
```

Status queries and asynchronous state notifications are separate from execution commands:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 220
    nodeSpacing: 22
    rankSpacing: 28
    padding: 10
    diagramPadding: 8
  look: classic
  fontFamily: "system-ui, sans-serif"
  theme: base
  themeVariables:
    fontFamily: "system-ui, sans-serif"
    fontSize: "14px"
    primaryColor: "#dbeafe"
    primaryTextColor: "#172b4d"
    primaryBorderColor: "#2563a6"
    lineColor: "#526780"
    secondaryColor: "#dcfce7"
    secondaryTextColor: "#14532d"
    secondaryBorderColor: "#39805a"
    tertiaryColor: "#fff1cc"
    tertiaryTextColor: "#713f12"
    tertiaryBorderColor: "#a66b16"
    clusterBkg: "#f1f5f9"
    clusterBorder: "#94a3b8"
    edgeLabelBackground: "#ffffff"
    actorBkg: "#dbeafe"
    actorBorder: "#2563a6"
    actorTextColor: "#172b4d"
    actorLineColor: "#94a3b8"
    signalColor: "#526780"
    signalTextColor: "#172b4d"
    activationBkgColor: "#dcfce7"
    activationBorderColor: "#39805a"
---
flowchart LR
    query["simulation_status_request"] --> snapshot["SimulationStatus snapshot"]
    initializing["NOTREADY"] -. "state update" .-> notification["SimulationStatus async message"]
    paused["PAUSED"] -. "state update" .-> notification
    running["RUNNING"] -. "state update" .-> notification
    closed["NONE"] -. "state update" .-> notification
```

The message has the experiment identifier in `exp_id` and the state name as a plain string in `content`:

```json
{"type":"SimulationStatus","content":"RUNNING","exp_id":"exp"}
```

The pushed lifecycle values used by the server are `NOTREADY`, `RUNNING`, `PAUSED` and `NONE`. `NOTREADY` marks
initialization or another controller operation that temporarily makes execution unavailable. When a controller is
disposing, the server reports `NONE`, even if a late update would otherwise report `RUNNING` or `PAUSED`. Repeated
updates with the same state for the same experiment are suppressed. The `FINISHED` enum value is not
the server's run-completion event: when a stop condition is reached, the experiment pauses and the server sends a
separate `SimulationEnded` event.

`simulation_status_request` returns a snapshot using the same `SimulationStatus` message format. It derives that
snapshot from the controller: `RUNNING`, `PAUSED` or `NONE`. It does not subscribe the client to future messages, and
the snapshot does not include transient `NOTREADY` updates. A request requires the experiment's `exp_id` in headless
mode; it is optional in GUI mode. Any connection can send it (see `socket_id` above for headless experiments loaded by
another connection).

During `load`, lifecycle updates are deferred until after the command response. If several state updates happen while
loading, the server keeps the latest one for delivery. Install a WebSocket message handler before sending `load` so
the client can store its `exp_id` from the response and then process the corresponding lifecycle notification. Other
asynchronous message types are not necessarily deferred and can arrive before the `load` response.

### Status-bar messages

Status-bar messages are separate from experiment lifecycle status. GAMA or model code can publish informational,
error or neutral text in the local status bar. The WebSocket forwards these messages only when the experiment's
status-bar forwarding is enabled: `load.platform_status` defaults to `false`, and `platform_status_subscribe` or
`platform_status_unsubscribe` changes the setting for the owning connection. `console` is an independent option
that controls `SimulationOutput` and `SimulationDebug` messages.

An example status-bar update wraps its JSON-text payload as a string in the outer message; clients that need the
individual `message`, `icon` or `color` values can parse `content` a second time:

```json
{"type":"SimulationStatusInform","content":"{\"message\":\"Loading data\",\"icon\":null}","exp_id":"exp"}
```

Status errors use `SimulationStatusError` with a `message` field in that inner JSON text. Disabling status-bar
forwarding affects only WebSocket delivery; it does not change local GAMA status output. The lifecycle
`SimulationStatus` messages and the `SimulationEnded` completion event are not disabled by this setting.

To enable status-bar messages for an already loaded experiment, send `platform_status_subscribe` and wait for its
successful response. While the experiment is running, the change is applied between simulation cycles. The
acknowledgement reports the new subscription state; it does not replay earlier status-bar messages.

### Responses and completion

A successful GUI load returns `CommandExecutedSuccessfully` with the experiment name in `content`. Use that returned string as `exp_id` in subsequent requests. Headless mode returns its generated experiment ID instead. Missing required fields or malformed parameter objects return `MalformedRequest`; missing files, unknown experiments and invalid stop conditions return `UnableToExecuteRequest`.

Output from `global init` can arrive **before** the load response. Always install a message handler before sending the request, and distinguish command responses (which include `command`) from asynchronous simulation messages.

Send `{"type":"play","exp_id":"exp"}` to run the experiment. GUI experiments retain their usual autorun preference; declare `autorun: false` if the client should start execution explicitly.

In headless mode, `play` applies the start transition and sends `RUNNING` before acknowledging success,
without waiting for a simulation cycle. The simulation still runs asynchronously. A headless `play` with
`sync: true` and a non-empty `until` field in that **play request**, or a batch experiment, retains its deferred
response until completion. The `play.until` field only controls response timing; the stop condition itself must be
declared by the model or supplied as `load.until`.

The `stepBack` command (or its `back` alias) requires an experiment declared with `record: true`.
In both GUI and headless modes, non-record experiments return `UnableToExecuteRequest` with an
explanation, whether `sync` is omitted, `false`, or `true`; no backward step is submitted to the controller.

When the stop condition becomes true, the GUI experiment pauses and emits one `SimulationEnded` event with empty `content` and its `exp_id`. No further steps are executed until the experiment is reloaded. The displays remain open for inspection.

Send a `reload` request to initialize another run. Forwarding settings are retained. `reload` can supply new `parameters` in either supported format and `until`; parameters omitted from reload retain their current values. An omitted or empty reload `until` clears the previous stop condition, so resend it to retain a limit.

In headless mode, reloading a running experiment pauses execution and waits for the current experiment
cycle to finish before rebuilding it, then resumes execution. An experiment that was paused stays paused.

`stop` closes the experiment, unlike `pause` or reaching an `until` condition. Wait for its
`CommandExecutedSuccessfully` response before sending another lifecycle command, discard the old `exp_id`,
and use `load` (not `reload`) to open an experiment again. The GUI sends `SimulationStatus` with `content`
`NONE` when closing; a finishing cycle cannot change a disposing experiment back to `PAUSED` or `RUNNING`.
Lifecycle notifications and command replies are separate messages and can arrive in either order.
Successful `reload` replies have empty `content`: keep the existing `exp_id` rather than replacing it.

GUI mode remains interactive, single-experiment mode, not a replacement for headless multi-experiment execution. In particular, GUI `play` acknowledges starting execution; it does not implement headless `play`'s deferred `sync: true` response. Wait for `SimulationEnded` to detect completion.

### Compatibility notes: Stop lifecycle correction (#988)

This correction does not change GAML syntax, WebSocket command names, JSON fields, or response formats.
Existing models do not require changes, and headless command handling is unchanged. The following
observable behavior changes apply:

| Surface | Change |
|---|---|
| Experiment state queries | `GAMA.getExperimentState()` returns `NONE` for a disposing controller, even if its paused flag is still set. |
| GUI lifecycle notifications | A disposing experiment cannot emit a late `PAUSED`, `RUNNING`, or `NOTREADY` state after closure. Notifications are serialized to preserve delivery order. |
| GUI notification deduplication | A different experiment or destination connection can receive a notification even when the state name is unchanged. Clients must not assume a fixed notification count. |
| Bundled browser connector | Load, Reload and Stop requests wait for their replies before another Load, Reload or Stop can be sent, including with Headless mode enabled. This is a connector-side restriction, not a new server protocol requirement. |

Clients should process lifecycle notifications as state updates, not count them or depend on transient
shutdown states. Treat a successful Stop reply as confirmation that the experiment is closed; use Pause
to suspend an experiment that should later resume. Keep command-response handling separate from
asynchronous status handling. Clients following these rules should remain compatible; clients relying
on the previous shutdown race or notification suppression may need adjustments.

### Headless batch experiments

For a `mode: batch` experiment, `play` runs the complete exploration, including all parameter sets and repetitions.
The experiment's `until` condition (or its override supplied by `load`) stops each individual simulation, not the
whole batch. The server emits one `SimulationEnded` event when the exploration finishes, even without a client-supplied
`until`. A batch `play` with `sync: true` defers its response until that event. Further `play` and `step` requests are
refused once the batch is complete; load a new experiment to run another batch.

## Complete example

See the [desktop server example](DesktopServer#complete-example) for a GAML model and Node.js client. When adapting the client to a headless server, pass the `exp_id` returned in the `load` response's `content` to `play` and other experiment commands.
