---
title: "Defining Parameters"
---

[//]: # (startConcept|define_parameters)
[//]: # (keyword|concept_parameter)
[//]: # (keyword|concept_gui)

An experiment can expose selected global variables as input parameters. In a GUI experiment, users can set these values before starting or restarting a simulation. In a batch experiment, the same declarations define values or ranges to explore.

## Defining parameters

Declare a parameter with the `parameter` statement inside an experiment. Give it a label and use `var:` to refer to a variable declared in `global`.

```
global {
    int my_integer_global_value <- 5;
}

experiment MyExperiment mode: gui {
    parameter "My integer global value" var:my_integer_global_value;
}
```
In a GUI experiment, the parameter is presented in the experiment interface with the label declared in the statement.

The variable needs an initial value. Set it in the `global` declaration, or provide it in the parameter declaration with `init:` or `<-`.

```
global {
    int my_integer_global_value;
}

experiment MyExperiment mode: gui {
    parameter "My integer global value" var: my_integer_global_value init: 5;
}
```

## Additional facets

Use `category:` to group related parameters in the experiment interface:

```
global {
    int attr_1 <- 5 ;
    int attr_2 <- 5 ;
    int attr_3 <- 5 ;
}

experiment MyExperiment mode: gui {
    parameter "attr 1" category: "Category 1" var: attr_1 <- 5;
    parameter "attr 2" category: "Category 1" var: attr_2 <- 5;
    parameter "attr 3" category: "Category 2" var: attr_3 init: 5;
}
```

![The Parameters view groups the three declared parameters under Category 1 and Category 2](/resources/images/definingGUIExperiment/parameters_categories_current.png)

Use `among:` to list the accepted values, or use `min:`, `max:` and `step:` to define a numeric range for the parameter.

```
global {
    string fruit <- "none" ;
    string vegetable <- "none";
    int integer_variable <- 5;
}

experiment MyExperiment mode: gui {
    parameter "fruit" category:"food" var: fruit <- "none" among:["none","apple","banana"] ;
    parameter "vegetable" category:"food" var: vegetable <- "none" among:["none","cabbage","carrot"];
    parameter "integer variable" category:"other"var: integer_variable <- 5 min:0 max:100 step:5;
}

```

The interface control depends on the declared values: a finite `among:` list offers choices, while numeric bounds and a step define a range.

Parameter facets define the values offered by that experiment. If a constraint must always hold in the model, enforce it in the model logic as well; a parameter range alone does not impose a general rule on every use of the variable.

![Parameter View with parameters defined with possible values.](/resources/images/definingGUIExperiment/parameters_possible_values.png)

[//]: # (endConcept|define_parameters)
