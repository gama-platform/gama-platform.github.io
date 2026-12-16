---
title: "Control Architectures"
---

[//]: # (keyword|concept_architecture)

GAML lets a species use a control architecture to organize how its agents behave at each scheduled step. A species has one architecture, selected with the `control:` facet. If the facet is omitted, GAMA uses `reflex`. The population schedule and `frequency:` still determine when agents are stepped; the architecture determines what each agent does during that step.

[//]: # (keyword|concept_behavior)
Architectures supplement the [common behavior structure](DefiningActionsAndBehaviors#behaviors). The table compares their per-step behavior; lifecycle statements such as `init` and `abort` are separate.

For example, this species uses an FSM:
```
species dummy control: fsm {
}
```

| `control:` | Per-step behavior | Useful when |
|---|---|---|
| omitted or `reflex` | Runs the species' `reflex` statements in declaration order. | Behavior is a straightforward sequence of recurring actions. |
| [`fsm`](#finite-state-machine) | Runs reflexes, then the current state and its transitions. | Behavior depends on a discrete mode or stage. |
| [`weighted_tasks`](#task-based) | Runs reflexes, then the single task with the highest positive weight. The first declared task wins a tie. | One task should take precedence over alternatives. |
| [`sorted_tasks`](#task-based) | Runs reflexes, then all tasks from highest to lowest weight. | Several tasks should run in priority order. |
| [`probabilistic_tasks`](#task-based) | Runs reflexes, then chooses one task with probability proportional to its weight. Use non-negative weights with a positive total. | One of several tasks should be sampled according to relative weights. |
| [`rules`](#rules-based-architecture) | Runs reflexes, then every rule whose condition is true, in descending priority order. | Multiple condition-and-priority rules may apply in one step. |
| [`user_first`](#user_only-user_first-user_last) | Runs the user-control state, then reflexes. | User input should be handled before automatic behavior. |
| [`user_last`](#user_only-user_first-user_last) | Runs reflexes, then the user-control state. | Automatic behavior should run before user input. |
| [`user_only`](#user_only-user_first-user_last) | Runs the user-control state without reflexes. | Agent behavior should be controlled entirely through the UI. |
| `simple_bdi`, `parallel_bdi` | Run BDI behavior; see the [BDI guide](https://github.com/gama-platform/gama/wiki/BDIAgents). | The model uses beliefs, desires, intentions, plans, or norms. |

`fsm`, `rules`, the task architectures, and the user-control architectures are provided by
`gama.extension.architectures`; `simple_bdi` and `parallel_bdi` are provided by
`gama.extension.bdi`. Both are included in standard GAMA products. Custom products or launches
that select bundles manually must include the bundle used by the model.

An [exhaustive list of the architectures available with GAMA](BuiltInArchitectures) provides all the variables and additional actions provided by an architecture.

[//]: # (startConcept|finite_state_machine)
[//]: # (keyword|architecture_fsm)
[//]: # (keyword|concept_fsm)
## Finite State Machine

**FSM (Finite State Machine)** is a finite state machine-based behavior model. During its life cycle, the agent can be in several states. At any given time step, it is in one single state. Such an agent needs to have one initial state (the state in which it will be at its initialization).

At each simulation step, the agent runs its reflexes and then its current state. Within that state, GAMA:

1. Executes the `enter` block, but only when the agent has just entered the state.
2. Executes the state's other statements.
3. Evaluates transitions in declaration order and takes the first one whose condition is true.

An agent has one current state at a time. Only that state’s statements and transitions are evaluated during the step.

The state diagram below shows the basic idea: conditional transitions move the agent between states.

```mermaid
---
config:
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
stateDiagram-v2
    [*] --> Idle
    Idle --> Working: condition is true
    Working --> Idle: condition is true
```

### Declaration

Using the FSM architecture for a species require to use the **control** facet:

```
species dummy control: fsm {
   ...
}
```

### `state` statement

#### Facets

* `initial`: a boolean expression, indicates the initial state of the agent (only one state with `initial` set to true is allowed in a species).
* `final`: a boolean expression, indicates the final state of the agent.

#### Sub Statements

* `enter`: a sequence of statements to execute upon entering the state.
* `exit`: a sequence of statements to execute right before exiting the state. Note that the `exit` statement will be executed even if the fired transition points to the same state (the FSM architecture in GAMA does not implement 'internal transitions' like the ones found in UML statecharts: all transitions, even "self-transitions", follow the same rules).
* `transition`: allows to define a condition that, when evaluated to true, will designate the next state of the life-cycle. Note that the evaluation of transitions is short-circuited: the first one that evaluates to true, in the order in which they have been defined, will be followed. I.e., if two transitions evaluate to true during the same time step, only the first one will be triggered.

Things worth to be mentioned regarding these sub-statements:

* Obviously, only one definition of `exit` and `enter` is accepted in a given `state`.
* `transition` statements written in the middle of the state statements will only be evaluated at the end, so, even if it evaluates to true, the remaining of the statements found after the definition of the transition will be nevertheless executed. So, despite the appearance, a transition written somewhere in the sequence will "not stop" the state at that point (but only at the end).

#### Definition
A state can contain several statements that will be executed, at each time step, by the agent. There are three exceptions to this rule:

1. statements enclosed in `enter` will only be executed when the state is entered (after a transition, or because it is the initial state).
1. Those enclosed in `exit` will be executed when leaving the state as a result of a successful transition (and before the statements enclosed in the transition).
1. Those enclosed in a transition will be executed when performing this transition (but after the `exit` sequence has been executed).

For example, consider the following example:

```
species dummy control: fsm {       
    state state1 initial: true { 
	write string(cycle) + ":" + name + "->" + "state1";
	transition state2 when: flip(0.5) {
	    write string(cycle) + ":" + name + "->" + "transition to state1";
	}
	transition state3 when: flip(0.2) ; 
    }

    state state2 {
	write string(cycle) + ":" + name + "->" + "state2";
	transition state1 when: flip(0.5) { 
	    write string(cycle) + ":" + name + "->" + "transition to state1";
	}
	exit {
	    write string(cycle) + ":" + name + "->" + "leave state2";
	}
    }
	
    state state3 {
	write string(cycle) + ":" + name + "->" + "state3";
	transition state1 when: flip(0.5)  {
	    write string(cycle) + ":" + name + "->" + "transition to state1";
	}
	transition state2 when: flip(0.2)  ;
    }   
}
```

The dummy agents start at _state1_. At each simulation step, they have a probability of 0.5 to change their state to _state2_. If they do not change their state to _state2_, they have a probability of 0.2 to change their state to _state3_. In _state2_, at each simulation step, they have a probability of 0.5 to change their state to _state1_. In _state3_, at each simulation step, they have a probability of 0.5 to change their state to _state1_. If they do not change their state to _state1_, they have a probability of 0.2 to change their state to _state2_.

Here a possible result that can be obtained with one dummy agent:

```
0:dummy0->state1
0:dummy0->transition to state1
1:dummy0->state2
2:dummy0->state2
2:dummy0->leave state2
2:dummy0->transition to state1
3:dummy0->state1
3:dummy0->transition to state1
4:dummy0->state2
5:dummy0->state2
5:dummy0->leave state2
5:dummy0->transition to state1
6:dummy0->state1
7:dummy0->state3
8:dummy0->state2
```

[//]: # (endConcept|finite_state_machine)

[//]: # (startConcept|task_based)
[//]: # (keyword|concept_task_based)
[//]: # (keyword|architecture_probabilistic_tasks)
[//]: # (keyword|architecture_weighted_tasks)
[//]: # (keyword|architecture_sorted_tasks)
## Task-Based

GAMA provides three **task-based** architectures. A species can define several tasks; each task has a `weight:` expression evaluated at every step. The selected architecture determines whether one task or all tasks run:

* `weighted_tasks` runs only the task with the highest positive weight. If positive weights tie, the first declared task is selected.
* `sorted_tasks` runs every task, from highest weight to lowest.
* `probabilistic_tasks` selects one task at random, with probability proportional to its weight. Use non-negative weights whose sum is greater than zero; equal weights give each task the same chance.

### Declaration

Using a task architecture requires the **control** facet:

```
species dummy control: weighted_tasks {
   ...
}
```

```
species dummy control: sorted_tasks {
   ...
}
```

```
species dummy control: probabilistic_tasks {
   ...
}
```

### `task` statement

#### Facets
Besides a sequence of statements like `reflex`, a task contains the following additional facet:

* `weight`: Mandatory. The priority level of the task.

#### Definition
Like a `reflex`, a `task` is a sequence of statements. The `weight:` expression is reevaluated every step, so the selected task or execution order can change as the model state changes.

For example, consider the following example:
```
species dummy control: weighted_tasks {   
    task task1 weight: cycle mod 3 { 
	write string(cycle) + ":" + name + "->" + "task1";
    }
    task task2 weight: 2 { 
	write string(cycle) + ":" + name + "->" + "task2";
    }
}
```

As the **weighted\_tasks** control architecture was chosen, at each simulation step, the dummy agents execute only the task with the highest weight. Here, `task1` has weight `cycle mod 3` and `task2` has weight `2`. At cycles where `cycle mod 3` is `0` or `1`, `task2` has the greater weight. When it is `2` (cycles 2, 5, ...), the weights are equal, so the first declared task, `task1`, is selected.

Here the result obtained with one dummy agent:
```
0:dummy0->task2
1:dummy0->task2
2:dummy0->task1
3:dummy0->task2
4:dummy0->task2
5:dummy0->task1
6:dummy0->task2
```

[//]: # (endConcept|task_based)

## Rules-based architecture

The behavior of an agent with the rules-based architecture can contain `reflex` and `do_rule` statements. Reflexes run first. Then every rule whose `when:` condition is true runs, ordered by decreasing `priority:`; this is not a first-match rule system. If `priority:` is omitted, its value is zero.

### Declaration

Using the rules-based architectures for a species requires to use the **control** facet:

```
species dummy control: rules {
   ...
}
```

### `do_rule` statement

#### facets

* `when`: (boolean), the condition that needs to be fulfilled to execute the rule.
* `priority`: (float), an optional priority for the rule, which is used to sort activable rules and run them in that order.

#### Definition

Like `reflex`, `do_rule` is a sequence of statements that can be executed, at each time step, by the agent. They are executed if and only if their condition (`when` facet) is fulfilled. Among all the rules that fulfill their condition, the tasks are executed in the decreasing order of their priority (`priority` facet).

For example, consider the following example:

```
species simple_rules_statements control: rules {
	
    int priority_of_a <- 0 update: rnd(100);
    int priority_of_b <- 0 update: rnd(100);
	
    reflex show_priorities {
	write "Priority of rule a = " + priority_of_a + ", priority of rule b = " + priority_of_b;
    }

    do_rule a when: priority_of_a < 50 priority: priority_of_a {
	write "  Rule a fired with priority: " + priority_of_a;
    }
	
    do_rule b when: priority_of_b > 25 priority: priority_of_b {
	write "  Rule b fired with priority: " + priority_of_b;
    }
}
```

At each simulation step, first, the agents update the priority values associated with the rules. The `reflex` will first display these values. Then the conditions are evaluated and the rules that can be executed are executed in their priority order.

Here a possible result:
```
Priority of rule a = 38, priority of rule b = 32
  Rule a fired with priority: 38
  Rule b fired with priority: 32
Priority of rule a = 91, priority of rule b = 32
  Rule b fired with priority: 32
Priority of rule a = 37, priority of rule b = 2
  Rule a fired with priority: 37
Priority of rule a = 77, priority of rule b = 90
  Rule b fired with priority: 90
Priority of rule a = 32, priority of rule b = 23
  Rule a fired with priority: 32
Priority of rule a = 18, priority of rule b = 7
  Rule a fired with priority: 18
Priority of rule a = 95, priority of rule b = 94
  Rule b fired with priority: 94
Priority of rule a = 20, priority of rule b = 5
  Rule a fired with priority: 20
Priority of rule a = 78, priority of rule b = 47
  Rule b fired with priority: 47
Priority of rule a = 77, priority of rule b = 76
  Rule b fired with priority: 76
```

[//]: # (startConcept|user_control_architecture)
[//]: # (keyword|concept_gui)
[//]: # (keyword|architecture_user_first)
[//]: # (keyword|architecture_user_last)
[//]: # (keyword|architecture_user_only)
## User Control Architecture

### `user_only`, `user_first`, `user_last`

A specific type of control architecture has been introduced to allow users to take control of an agent during the course of the simulation. When the user gets control of the agent, a control panel will appear in the interface. This architecture can be invoked using three different keywords: `user_only`, `user_first`, `user_last`.
```
species user control: user_only {
   ...
}
```

With `user_first`, the user-control state runs before the agent's reflexes. With `user_last`, reflexes run first and the user-control state runs afterward. `user_only` runs the user-control state without reflexes.

### Additional attribute

Agents using these architectures have a boolean `user_controlled` attribute, initially `true`. Setting it to `false` skips the user-control state; `user_first` and `user_last` still run their reflexes, while `user_only` does not run reflexes.

### `user_panel`

This control architecture is a specialization of the Finite State Machine Architecture where the "behaviors" of agents can be defined by using new constructs called `user_panel` (and one `user_init`), mixed with `state` or `reflex`. This `user_panel` translates, in the interface, in a semi-modal view that awaits the user to choose action buttons, change attributes of the controlled agent, etc. Each `user_panel`, like a `state` in FSM, can have an `enter` and `exit` sections, but it is only defined in terms of a set of `user_command`s which describe the different action buttons present in the panel.

`user_command` can also accept inputs, in order to create more interesting commands for the user. This uses the `user_input` statement (and not operator), which is basically the same as a temporary variable declaration whose value is asked to the user.

As `user_panel` is a specialization of `state`, the modeler has the possibility to describe several panels and choose the one to open depending on some condition, using the same syntax than for finite state machines:

* either adding `transitions` to the user\_panels,
* or setting the `state` attribute to a new value, from inside or from another agent.

This ensures great flexibility for the design of the user interface proposed to the user, as it can be adapted to the different stages of the simulation, etc...

Follows a simple example, where, every 10 steps, and depending on the value of an attribute called "advanced", either the basic or the advanced panel is proposed. (The full model is provided in the GAMA model library.)

```
species user control: user_only {
   user_panel default initial: true {
      transition "Basic Control" when: every (10 #cycles) and !advanced_user_control;
      transition "Advanced Control" when: every(10 #cycles) and advanced_user_control;
   }
   
   user_panel "Basic Control" {
      user_command "Kill one cell" {
         ask (one_of(cell)){
            do die();
         }
      }
      user_command "Create one cell" {
        create cell ;
      } 
      transition default when: true;
   }
   user_panel "Advanced Control" {
      user_command "Kill cells" {
        user_input "Number" returns: number type: int <- 10;
        ask (number among cell){
           do die();
        }
      }
      user_command "Create cells" {
        user_input "Number" returns: number type: int <- 10;
        create cell number: number ;
      } 
      transition default when: true;
   }
}
```

Mark the first panel to display with `initial: true`. If the architecture has a single panel, it is selected even without that facet; when there are multiple panels, mark one as initial. Later panels can be selected with transitions or by assigning `state` to an existing panel name.

A special panel called `user_init` is invoked only once when the agent is initialized, if it is defined.
If there is no panel or a panel contains no `user_command`, the control view is not opened. `user_only`
still evaluates its current state or panel, if one exists, but does not run reflexes; if the species
defines no state or panel behavior, it has no automatic per-step behavior.

[//]: # (endConcept|user_control_architecture)

## Other Control Architectures

Some other control architectures are available in additional plugins. For instance, [BDI (Belief, desire, intention) architecture](https://github.com/gama-platform/gama/wiki/BDIAgents) is available. Feel free to read about it if you want to learn more.

Do you need some other control architectures for your model? Feel free to make your suggestion to the team of developers through the [mailing list](https://groups.google.com/forum/#!forum/gama-platform). Remember also that GAMA is an open-source platform, you can design your own control architecture easily. Go to the section Community/contribute if you want to jump into coding!
