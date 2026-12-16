---
title: "Variables and Attributes"
---



Variables and attributes represent named data that can be used in an expression. They can be accessed depending on their _scope_:

* the scope of attributes declared in a species is itself, its child species and its micro-species.
* the scope of temporary variables is the one in which they have been declared, and all its sub-scopes.
* attributes declared in the `global` section of a model can be named directly from any species of that model, from the species nested inside them, and from the sections of its experiments.
Outside its _scope_ of validity, an expression cannot use a variable or an attribute directly. Attributes, and attributes only, can then be reached in a remote fashion, through the dotted notation applied to the agent that owns them (see [here](#remote-access)). Nothing can be reached remotely from a temporary variable: naming a variable that is not in the scope of the expression is reported by the compiler when the model is compiled, not when it runs.

## Direct Access
When an agent wants to use either one of the variables declared locally, one of the attributes declared in its species (or parent species), one of the attributes declared in the macro-species of its species, it can directly invoke its name and the compiler will do the rest (i.e. finding the variable or attribute in the right scope).
For instance, we can have a look at the following example:

```
species animal {
   float energy <- 1000 min: 0 max: 2000 update: energy - 0.001;
   int age_in_years <- 1 update: age_in_years + int (time / 365);
   
   action eat (float amount <- 0) {
       float gain <- amount / age_in_years;
       energy <- energy + gain;
   }

   reflex feed {
      int food_found <- rnd(100);
      do eat (amount: food_found); 
   }

}
```

### Species declaration

Everywhere in the species declaration, we are able to directly name and use:
* `time`, a global built-in variable,
* `energy` and `age_in_years`, the two species attributes.

Nevertheless, in the species declaration, but outside of the action `eat` and the reflex `feed`, we **cannot** name the variables:

* `amount`, the argument of `eat` action,
* `gain`, a local variable defined into the `eat` action,
* `food_found`, the local variable defined into the `feed` reflex.

### `eat` action declaration
In the `eat` action declaration, we can directly name and use:

* `time`, a global built-in variable,
* `energy` and `age_in_years`, the two species attributes,
* `amount`, which is an argument to the action `eat`,
* `gain`, a temporary variable within the action.

We **cannot** name and use the variables:

* `food_found`, the local variable defined into the `feed` reflex.

### `feed` reflex declaration
Similarly, in the `feed` reflex declaration, we can directly name and use:
* `time`, a global built-in variable,
* `energy` and `age_in_years`, the two species attributes,
* `food_found`, the local variable defined into the reflex.

But we **cannot** access the variables:

* `amount`, the argument of `eat` action,
* `gain`, a local variable defined into the `eat` action.

## Remote Access
When an expression needs to get access to the attribute of an agent which does not belong to its scope of execution, a special notation (similar to that used in Java) has to be used:

```
remote_agent.variable
```

where `remote_agent` can be the name of an agent, an expression returning an agent, or one of the [pseudo-variables](PseudoVariables) (`self`, `myself`, `each`). For instance, if we modify the previous species by giving its agents the possibility to feed another agent found in its neighborhood, the result would be:

```
species animal {
   float energy <- 1000 min: 0 max: 2000 update: energy - 0.001;
   int age_in_years <- 1 update: age_in_years + int (time / 365);
   action eat (float amount <- 0.0) {
       float gain <- amount / age_in_years;
       energy <- energy + gain;
   }
   action feed (animal target) {
       if (target != nil) and (target.energy < energy) { // verifies that the agent exists and that it needs to be fed
           ask target {
               do eat amount: myself.energy / 10; // asks the agent to eat 10% of our own energy
           }
           energy <- energy - (energy / 10); // reduces the energy by 10%
       }
   }
   reflex find_someone_to_feed {
       list<animal> candidates <- agents_at_distance (10) of_species animal; // gathers all the neighbors
       animal agent_to_feed <- candidates with_min_of (each.energy); // grabs one agent with the lowest energy
       do feed target: agent_to_feed; // tries to feed it
   }
}
```

In this example, `target.energy`, `myself.energy` and `each.energy` show three different remote accesses to the attribute `energy`: the first names the agent passed as an argument, the second the agent that issued the `ask`, the third each candidate of the list on the left of the operator. The dotted notation used here can be employed in assignments as well. For instance, an action allowing two agents to exchange their energy could be defined as:

```
action random_exchange() {//exchanges our energy with that of the closest agent
     animal one_agent <- agent_closest_to (self);
     float temp <- one_agent.energy; // temporary storage of the agent's energy
     one_agent.energy <- energy; // assignment of the agent's energy with our energy
     energy <- temp;
}
```
