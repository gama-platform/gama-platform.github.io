---
title: "Multi-level architecture"
---

[//]: # (startConcept|multi_level)
[//]: # (keyword|concept_multi_level)

The multi-level architecture offers the modeler the following possibilities: the declaration of a species as a micro-species of another species, the representation of an entity as different types of agent (i.e., GAML species), the dynamic migration of agents between populations.

## Declaration of micro-species

A species can have other species as **micro-species**. Declare a micro-species inside its host species; this can be done at any level of the species hierarchy, not only inside `global`.

The GAMA library's [Incremental Model 6](IncrementalModel_step6) declares `people_in_building` inside `building`. The child species inherits from `people` and belongs to its enclosing building species:

```gaml
species building {
    species people_in_building parent: people schedules: [] {
    }
}
```

Each nested declaration defines a micro-species of its enclosing species, wherever that species appears in the hierarchy. The examples below show how agents are created and how the host and micro-agents are accessed.

```
species macro_species {
      species micro_species_in_group {
      }
}
```

In the above example, `micro_species_in_group` is a micro-species of `macro_species`. An agent of `macro_species` can have agents `micro_species_in_group` as micro-agents. Agents of `micro_species_in_group` have an agent of `macro_species` as `host` agent.

As the species `micro_species_in_group` is declared inside the species `macro_species`, `micro_species_in_group` will return a list of `micro_species_in_group` agent inside the given `macro_species` agent.

```
global {
    init {
	create macro_species number:5;
    }
}

species macro_species  {	
    init {
	create micro_species_in_group number: rnd(10);
	write "the macro species agent named "+name+" contains "+length(micro_species_in_group)+" agents of micro-species.";
    }

    species micro_species_in_group { }
}

experiment my_experiment mode: gui { }
```

In the above example, we create 5 macro-species agents, and each one creates a random number of inner micro-species agents. We can see that `micro_species_in_group` refers to the list of micro-species agents inside the given macro-species agent.

## Access to micro-agents, host agent

To access micro-agents (from a macro-agent), and to host agent (from a micro-agents), you have to use two built-in attributes.

The `members` built-in attribute is used inside the macro-agent, to get the list of all its micro-agents.

```
species macro_species  {
    init {
	create first_micro_species number: 3;
	create second_micro_species number: 6;
	write "the macro-agent named "+name+" contains "+length(members)+" micro-agents.";
    }
	
    species first_micro_species { }
    
    species second_micro_species { }
}
```

The `host` built-in attribute is used inside a micro-agent to get its host macro-agent.

```
species macro_species {
	
    micro_species_in_group micro_agent;
	
    init {
	create micro_species_in_group number: rnd(10);
	write "the macro-agent named "+name+" contains "+length(members)+" micro-agents.";
    }
	
    species micro_species_in_group {
    	init {
    	    write "the micro-agent named "+name+" is hosted by "+host;
    	}
    }
}
```

NB: We already said that the `world` agent is a particular agent, instantiated just once. In fact, the world agent is the host of all the agents. You can try to get the host for a regular species agent, you will get the `world` agent itself (named as you named your model). You can also try to get the members of your `world` (from the global scope for example), and you will get the list of the agents presents in the world.

```
global {
    init {
	create macro_species number:5;
	write "the world has "+length(members)+" members.";
    }
}

species macro_species  {	
    init {
	write "the macro agent named "+name+" is hosted by "+host;
    }
}
```

## Representation of an entity as different types of agent

The multi-level architecture is often used in order to represent an entity through different types of agent. For example, an agent "bee" can have a behavior when it is alone, but when the agent is near from a lot of agents, he can changes his type to "bee_in_swarm", defined as a micro-species agent of a macro-species "swarm" agent. Another example: an agent "pedestrian" can have a certain behavior when walking on the street, and then change his type to "pedestrian_in_building" when he is in a macro-agent "building".

You have then to distinguish two different species to define your micro-species:

* The first can be seen as a regular species (it is the "bee" or the "pedestrian" for instance). We will name this species as "micro_species".
* The second is the real micro-species, defined inside the macro-species (it is the "bee_in_swarm" or the "pedestrian_in_building" for instance). We will name this species as "micro_species_in_group". This species has to inherit from the "micro_species" in order to allow migrations between `micro_species_in_group` and `micro_species`.

```
species micro_species { }

species macro_species  {	
    species micro_species_in_group parent: micro_species { }
}
```

## Dynamic migration of agents

In our example about bees, a "swarm" entity is composed of nearby flying "bee" entities. When a "bee" entity approaches a "swarm" entity, this "bee" entity will become a member of the group. To represent this, the modeler lets the "bee" agent change its species to "bee_in_swarm" species. The "bee" agent hence becomes a "bee_in_swarm" agent. To change species of an agent, we can use one of the following statements: `capture`, `release`, `migrate`.

[//]: # (keyword|statement_capture)
The statement `capture` is used by the "macro_species" to capture one (or several) "micro_species" agent(s), and turn it (them) to a "micro_species_in_group". You can specify which agent (or list of agents) you want to capture by passing them as the first argument of the statement `capture`. The facet `as` is used to cast the agent(s) from "micro_species" to the species "micro_species_in_group". You can use the facet `returns` to get the newly captured agent(s).

```
capture agents_of_micro_species as: micro_species_in_group;
```

[//]: # (keyword|statement_release)
The statement `release` is used by a "macro_species" agent to release one (or several) "micro_species_in_group" agent(s), and turn it (them) to a "micro_species". You can specify which agent (or list of agents) you want to release by giving them as the first argument of the `release` statement. The facet `as` is used to cast the agents from "micro_species_in_group" species to "micro_species" species. The facet `in` is used to specify the new host (by default, it is the host of the "macro_species"). You can use the facet `returns` to get the newly released agent(s).

```
release agents_of_micro_species_in_group as: micro_species in: world;
```

[//]: # (keyword|statement_migrate)
The statement `migrate`, less used, permits agents to migrate from one population/species to another population/species and stay in the same host after the migration. Read the GAML Reference to learn more about this statement.

[//]: # (endConcept|multi_level)

## Example:

Here is an example of micro_species that gather together in macro_species when they are close enough.

The macro agent hosts its members as a nested species. During the release phase, those members return to the world and the macro agent is removed.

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
flowchart TB
  world["World"] -->|contains| micro["Micro agents"]
  micro -->|captured as| nested["Nested micro agents"]
  nested -->|hosted by| macro["Macro agent"]
  macro -->|releases members to| world
```

```
model multilevel

global {
    int release_time <- 20;
    int capture_time <- 100;
    int remaining_release_time <- 0;
    int remaining_capture_time <- capture_time;
    init {
	create micro_species number:200;
    }
    reflex reflex_timer {
	if (remaining_release_time=1) {
	    remaining_release_time <- 0;
	    remaining_capture_time <- capture_time;
	} else if (remaining_capture_time=1) {
	    remaining_capture_time <- 0;
	    remaining_release_time <- release_time;
	}
	remaining_release_time <- remaining_release_time - 1;
	remaining_capture_time <- remaining_capture_time - 1;
    }
    reflex capture_micro_species when:(remaining_capture_time>0 and flip(0.1)) {
	ask macro_species {
	    list<micro_species> micro_species_in_range <- micro_species at_distance 1;
	    if (micro_species_in_range != []) {
		do capture_micro_species(micro_species_in_range);
	    }
	}
	ask micro_species {
	    list<micro_species> micro_species_list_to_be_captured <- micro_species at_distance 1;
	    if(micro_species_list_to_be_captured != []) {
		create macro_species {
		    location <- myself.location;
		    add myself to:micro_species_list_to_be_captured;
		    do capture_micro_species(micro_species_list_to_be_captured);
		}
	    }
	}
    }
}

species micro_species skills:[moving] {
    geometry shape <- circle(1);

    reflex move{
	do wander();
    }

    aspect base {
	draw shape border: #black;
    }	
}

species macro_species {
    geometry shape <- circle(1) update:circle(length(members));
	
    species micro_species_in_group parent:micro_species { }

    action capture_micro_species(list<micro_species> micro_list) {
	loop mic_sp over:micro_list {
	    capture mic_sp as:micro_species_in_group;
	}
    }
	
    reflex release_reflex when: (remaining_release_time>0 and flip(0.1)) {
	release members as: micro_species in:world;
	do die();
    }
	
    aspect base {
	draw shape border: #black;
	draw string(length(members)) color:#black size:4;
    }
}

experiment MyExperiment mode: gui {
    output {
	display MyDisplay renderer: 2d {
	    species macro_species aspect: base;
	    species micro_species aspect: base;
	}
    }
}
```
