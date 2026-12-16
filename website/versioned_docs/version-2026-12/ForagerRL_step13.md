---
title: "13. The multi-agent GAML bridge"
---


The `GamaParallelEnv` wrapper reads the `PetzAgent` species from the GAMA model. Its fields and returned data keys are visible in the [Python client wrapper](https://github.com/gama-platform/gama-pettingzoo/blob/8cf01c3228e7f430468ce8c9830a4951c0b2540e/src/gama_pettingzoo/gama_client_wrapper.py) and the [shipped Prison Escape controller](https://github.com/gama-platform/gama-pettingzoo/blob/8cf01c3228e7f430468ce8c9830a4951c0b2540e/examples/Prison%20Escape/controler.gaml). The package README at that revision instead describes `GamaMultiAgent` with different names and keys, so this page follows the wrapper and controller rather than the README example.

## Define the bridge species

The wrapper reads the active and possible agent identifiers, per-agent spaces, observations and infos; it writes actions and reads the `data` map after each GAMA step. The controller example publishes observations, rewards, terminations, truncations and infos under these exact keys:

```gaml
species PetzAgent {
    list<string> agents;
    list<string> possible_agents;
    map<string, unknown> observation_spaces;
    map<string, unknown> action_spaces;
    map<string, unknown> observations;
    map<string, float> rewards;
    map<string, bool> terminations;
    map<string, bool> truncations;
    map<string, map<string, unknown>> infos;
    map<string, unknown> actions;
    map<string, map<string, unknown>> data;

    action update_data {
        data <- [
            "Observations"::observations,
            "Rewards"::rewards,
            "Terminations"::terminations,
            "Truncations"::truncations,
            "Infos"::infos
        ];
    }
}
```

`possible_agents` identifies every agent for which the model provides spaces; `agents` contains those currently active in the episode. Define both space maps with one entry per possible agent. Each descriptor must be supported by the package's Gymnasium space converter and must match the values the model sends and accepts. The [shipped controller](https://github.com/gama-platform/gama-pettingzoo/blob/8cf01c3228e7f430468ce8c9830a4951c0b2540e/examples/Prison%20Escape/controler.gaml) shows a complete model-specific example of their initialization and update. This species declaration describes the package interface; it is not a complete Forager simulation. The Forager bridge, scheduling and reward logic still need joint validation.
