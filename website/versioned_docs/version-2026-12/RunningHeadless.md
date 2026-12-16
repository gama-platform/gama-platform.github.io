---
title: "Running GAMA without a graphical interface"
---


The GAMA headless launchers run models without opening the modeling interface. Use the mode that matches the task:

| Task | Mode | Guide |
|---|---|---|
| Run a parameter exploration declared in a GAML model | Batch experiment (`-batch`) | [Headless Batch](HeadlessBatch) |
| Run an existing XML experiment plan | Legacy runner | [Headless Legacy](HeadlessLegacy) |
| Control an experiment over WebSocket | Headless server (`-socket` or `-ssocket`) | [Headless Server](HeadlessServer) |
| Create, validate or run a `.gamx` playable model or `.gamp` project archive | Package commands | [Headless Server](HeadlessServer#headless-command-line-help-and-server-options) and the local `gama-headless -help` output |

Run `gama-headless.bat -help` on Windows or `./gama-headless.sh -help` on Linux or macOS to see options in the installed version. A writable workspace is needed for GAMA's runtime data.

## Platform log

GAMA writes its own diagnostics to `<workspace>/.metadata/gama.log` in addition to the console. The previous run's
file is kept as `gama.log.1`, and errors with a stack trace are also recorded in the Eclipse log,
`<workspace>/.metadata/.log`. For commands such as `-help`, `-validate`, `-test`, `-batch`, `-socket` or `-package`,
the launch scripts use a temporary workspace that is deleted after the run; pass a workspace with `-ws <path>` to keep
these files. Legacy XML runs keep their workspace in a `.workspace<N>` folder of the output directory.

The destination is set by the `gama.log.destination` JVM property in the `-vmargs` section of `Gama.ini`, which the
headless scripts also read:

| Value | Diagnostics (`DEBUG` messages, library logs) | Other standard output and errors |
|---|---|---|
| `console` | Console only | Console only |
| `both` (default in releases) | Console and `gama.log` | Console and `gama.log` |
| `file` | `gama.log` only | Console and `gama.log` |

Use `file` to keep the console limited to results. Standard output is never removed from the console, because some
modes use it to return results (for example `-help`, `-version`, `-validate` or the XML stream of `-p`). The GAMA
Server is not affected by this setting, as it communicates only over its WebSocket.
