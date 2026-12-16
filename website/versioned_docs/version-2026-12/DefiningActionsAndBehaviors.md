---
title: "Defining actions and behaviors"
---

[//]: # (startConcept|actions_and_behaviors)
[//]: # (keyword|concept_action)
[//]: # (keyword|concept_behavior)

Actions define operations an agent can perform when they are called. Behaviors define work that GAMA schedules for agents. With the default reflex architecture, `reflex` behaviors are evaluated on each simulation cycle.

## Actions

Declare a procedure with `action`. Declare a function with its return type before its name. Both forms can take arguments.

```gaml
species counter {
    int value <- 0;

    action increment(int amount) {
        value <- value + amount;
    }

    int doubled_value() {
        return value * 2;
    }

    reflex update when: value < 3 {
        do increment(1);
        write doubled_value();
    }
}
```

Arguments can also be passed by name. See the [action reference](Statements#action) for accepted declaration and call syntax.

## Reflexes

A reflex is scheduled by the species' control architecture. In the default reflex architecture, a reflex without `when:` is evaluated each cycle; with `when:`, it is evaluated when the condition is true.

The `init` block is different: it initializes an agent when that agent is created. A reflex can call an action, but it is not itself called as an action. Species with another control architecture follow that architecture's rules; see [control architectures](ControlArchitecture).

## Example

This model creates balloons at random intervals. Each balloon grows, can burst, and displays its calculated volume. The simulation pauses after ten balloons have burst.

![Balloons drawn as colored circles, each labeled with its calculated volume.](/resources/images/manipulateBasicSpecies/burst_the_baloon.png)

```gaml
model growing_balloons

global {
    geometry shape <- square(5#m);
    int burst_count <- 0;

    reflex create_balloon when: flip(0.1) {
        create balloon number: 1;
    }

    reflex pause_after_ten when: burst_count >= 10 {
        do pause();
    }
}

species balloon {
    float radius <- 0.1;
    rgb balloon_color;

    init {
        balloon_color <- rgb(rnd(255), rnd(255), rnd(255));
    }

    reflex grow {
        radius <- radius + 0.01;
        if (radius >= 0.5 and flip(0.2)) {
            do burst();
        }
    }

    float volume() {
        return 4.0 / 3.0 * #pi * radius ^ 3;
    }

    action burst() {
        world.burst_count <- world.burst_count + 1;
        do die();
    }

    aspect default {
        draw circle(radius) color: balloon_color;
        draw string(round(volume() * 1000) / 1000) color: #black;
    }
}

experiment growing_balloons mode: gui {
    output {
        display balloons {
            species balloon aspect: default;
        }
    }
}
```
[//]: # (endConcept|actions_and_behaviors)
