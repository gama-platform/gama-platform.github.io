---
title: "GAMA Server in the desktop GUI"
---


The desktop WebSocket server lets an external client control the experiment open in GAMA while you interact with its displays, parameters, and controls. It shares the current desktop experiment rather than running a separate experiment for each client. To run independent experiments without a graphical interface, use the [headless server](HeadlessServer).

## Enable the desktop server

The desktop server is **disabled by default**.

1. In **Preferences > Network > Server mode**, turn on **Enable GAMA server mode**.
2. Check **Port to which GAMA server is listening** (default: `1000`) and save the preferences. To start the server without changing the saved startup setting, use **Start** in the [Server Console](#desktop-server-console-and-controls) instead.
3. Connect your WebSocket client to `ws://localhost:1000`, substituting your configured port. GAMA sends a `ConnectionSuccessful` message when the connection opens.

![The Network preferences with the Server mode group open, showing the default port of 1000 and the server disabled.](/resources/images/preferences/pref_network.png)

To override the saved startup setting for a launch, add `-Dpref_enable_server=true` after the `-vmargs` line in [Gama.ini](UsingGamaFlags). Use `-Dpref_enable_server=false` to force it off.

Use the endpoint only on a trusted network. It does not authenticate clients, and connected clients can load local models, execute GAML, and change exposed platform preferences.

## Control the desktop experiment

- To open an experiment remotely, send [`load`](HeadlessServer#the-load-request) with the model's path **on the GAMA machine** and the experiment name. The experiment opens in GAMA with its usual displays and parameter view. To receive output from an experiment you open in GAMA, connect the client before opening it.
- A successful `load` returns the experiment name in `content`, not a generated ID. Desktop commands such as `{"type":"pause"}` address the current experiment and do not need `exp_id`. Providing an ID does not select a different experiment.
- Loading another experiment replaces the current one and may require confirmation in the GUI. A client can disable the confirmation for the running GAMA instance using [`set_preference`](HeadlessServer#set_preference); this affects the desktop user and all clients.
- Desktop [`play`](HeadlessServer#play) acknowledges the start without waiting for completion, even with `sync: true`. When the stop condition is reached, the experiment pauses, its displays stay open, and the loading client receives `SimulationEnded`. Use `reload` before running again. To close the experiment rather than pause it, use `stop`.

See the [shared WebSocket command reference](HeadlessServer#default-websocket-commands) for request fields and response formats.

## Messages in GUI mode

- **Experiment lifecycle:** `SimulationStatus` reports changes initiated by the desktop user as well as by clients. Lifecycle notifications are on by default for the connection that sends `load`; set `simulation_status: false` to turn them off. Any connected client can send `{"type":"simulation_status_subscribe"}` or `{"type":"simulation_status_unsubscribe"}` to change its own subscription, or `{"type":"simulation_status_request"}` to query the current state without subscribing. See the [state meanings and message format](HeadlessServer#experiment-lifecycle-status-simulationstatus).
- **Status bar and other output:** `platform_status` controls forwarding of status-bar text, independently of lifecycle status, and defaults to `false` on `load`. The loading connection can also change it with [`platform_status_subscribe` or `platform_status_unsubscribe`](HeadlessServer#platform_status_subscribe-and-platform_status_unsubscribe). Console, dialog, and asynchronous error forwarding have their own [`load` options](HeadlessServer#the-load-request). These options control only messages sent over WebSocket; local output stays visible, and modal dialogs may still need a desktop user's response.
- **Experiments opened in the GUI:** An experiment opened by the desktop user while clients are connected uses the most recently connected client and enables all forwarding options by default. Connecting another client does not transfer an already-open experiment's output to it. Other clients can still subscribe to lifecycle updates or query the current state.

Install a message handler before sending `load`: initialization output can arrive before the reply. A command reply includes `command`, which echoes the request; an unsolicited notification does not.

## Desktop server console and controls

Open **Views > Show View... > Server Console** in either the modeling or simulation perspective. This view is separate from the experiment consoles and remains available when the model layout hides them. It shows the server state, port, connections, requests, and errors with stack traces. Diagnostics are retained while the view is closed and across server restarts, up to 2,000 events or 200,000 characters, with each message capped at 16,384 characters.

The console opens by default with the other consoles in both perspectives. Once
closed, it remains closed in that perspective for the current workspace until reopened.

| Control | Effect |
|---|---|
| **Start**, **Stop**, **Restart** | Control the running server without changing the saved startup setting. Stopping or restarting disconnects clients but leaves the desktop experiment open. |
| **Port** | Select the port to save and use on the next **Start** or **Restart**. Changing the selection alone does not interrupt clients. Binding failures appear in the console. |
| **Clients (N)...** | List connected clients and their addresses. Disabled when no clients are connected. |
| Console tools | Find (`Cmd/Ctrl+F`), pause output, clear the view, change text size, or export the displayed text. Pausing affects only console output; clearing the view does not clear the retained journal. |

In the three-dots menu, **Server options > Enable at startup** changes the saved preference and starts or stops the running server. **Show client requests** hides or shows requests without removing them from the journal.

### Exchange logs

The Server Console is a diagnostic view, not a complete record of WebSocket traffic. Use **Server options > Log all exchanges to file** to record the full exchange and **Open exchange log** to open the current run's file.

You can also turn on **Log all GAMA server exchanges** in **Preferences > Network > Server mode**. The saved setting takes effect without restarting the server or disconnecting clients. If logging cannot be enabled, GAMA reports the error and rejects the preference change. **Server exchange log directory (restart required)** defaults to `~/.gama/server-logs/` and applies to the next server run. See [server exchange logs](HeadlessServer#server-exchange-logs) for the file format and handling of sensitive content.

## Complete example

Save this model as `server_load.gaml` on the machine running the desktop server. `autorun: false` keeps the experiment paused until the client sends `play`.

```gaml
model server_load

global {
    int var1 <- -100;
    int completed <- 0;

    init {
        write "Initial value: " + var1;
    }

    reflex tick {
        completed <- completed + 1;
    }
}

experiment exp mode: gui autorun: false {
    parameter "param" var: var1;
}
```

Save the following client as `client.mjs`. It uses the built-in WebSocket client in Node.js 22 or later. Leave GAMA with no experiment open, or be ready to confirm replacing the current experiment.

```javascript
const model = process.argv[2];
if (!model) throw new Error("Usage: node client.mjs /absolute/path/to/server_load.gaml");

const socket = new WebSocket("ws://localhost:1000");
socket.addEventListener("error", event => {
  console.error("WebSocket error", event);
  process.exitCode = 1;
});
socket.addEventListener("message", event => {
  const message = JSON.parse(event.data);
  console.log(message);

  if (message.command && message.type !== "CommandExecutedSuccessfully") {
    process.exitCode = 1;
    socket.close();
  } else if (message.command?.type === "load") {
    socket.send(JSON.stringify({ type: "play" }));
  } else if (message.type === "SimulationEnded") {
    socket.close();
  }
});
socket.addEventListener("open", () => {
  socket.send(JSON.stringify({
    type: "load",
    model,
    experiment: "exp",
    parameters: { var1: 42 },
    until: "completed >= 10",
    console: true,
    simulation_status: true
  }));
});
```

Run the client while the desktop server is listening on port `1000` (or update the URL in the script to match your port):

```sh
node client.mjs /absolute/path/to/server_load.gaml
```

The parameter view shows `42`, and the local GAMA console prints `Initial value: 42` rather than `-100`. If **Send console outputs to clients** is enabled (the default), the same text arrives as a `SimulationOutput` message. The client closes its connection when it receives `SimulationEnded`; the experiment stays open and paused.
