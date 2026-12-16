---
title: "Save and restore simulations"
---


GAMA supports two ways to preserve simulation state:

- write a snapshot to a file and restore it later;
- record states during an experiment and step back while it is running.

These mechanisms serve different purposes. File snapshots are persistent; experiment recording keeps history in memory for interactive rewind.

## Save a simulation to a file

Use the `save` statement with the `simulation` target. The current serialization formats are `json` and `binary`:

```gaml
model SaveSimulationExample

global {
    reflex save_state when: cycle = 5 {
        save simulation to: "simulation-state.json" format: json;
    }
}

experiment SaveSimulationExample mode: gui {}
```

The file stores the simulation state at the point where the statement runs. Choose a path that the GAMA process can write to. For repeated snapshots, include a changing value such as `cycle` in the file name.

Binary snapshots produced by older GAMA versions using FST are not compatible with GAMA 2026. Regenerate them with GAMA 2026; there is no automatic conversion. JSON is the other supported serialization format.

## Restore a simulation from a file

Use the `restore` statement to load a saved simulation state. For example, this model restores the snapshot during initialization:

```gaml
model RestoreSimulationExample

global {
    init {
        restore simulation from: file("simulation-state.json");
    }
}

experiment RestoreSimulationExample mode: gui {}
```

The file path is resolved by GAMA's file system. Make the snapshot available at that path before starting the model. The [`restore` statement reference](Statements#restore) documents the other supported restore targets and syntax.

## Record states and step back

To rewind an interactive experiment, enable recording on its declaration:

```gaml
model RecordSimulationExample

global {
    int count <- 0;

    reflex increment {
        count <- count + 1;
    }
}

experiment RecordSimulationExample mode: gui record: true {}
```

Recording keeps previous simulation states in memory. Use the experiment's **Step back** control or the [`step_back` action](ExperimentAgent#execution-actions) to return to an earlier recorded state. Without recording, there is no history to restore. Batch experiments cannot be recorded. The [`record` experiment facet](Statements#experiment) accepts a boolean expression, so recording can also be limited to selected cycles.

Rewinding restores simulation state. It does not undo effects outside that state, such as files already written, network messages sent, or database operations. See the [experiment declaration reference](Statements#experiment) and the [experiment agent guide](ExperimentAgent) for related controls.
