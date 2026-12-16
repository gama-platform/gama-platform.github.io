---
title: "Inheritance"
---

[//]: # (startConcept|inheritance)
[//]: # (keyword|concept_inheritance)

A species can inherit attributes, actions and behaviors from another species. This lets related species share a definition while adding or changing their own features.

## Declare a parent species

Use the `parent:` facet to identify the inherited species:

```gaml
species animal {
    int age <- 0;

    action grow() {
        age <- age + 1;
    }

    int age_in_human_years() {
        return age;
    }
}

species cat parent: animal {
    action grow() {
        invoke grow();
        write "The cat grew.";
    }

    int age_in_cat_years() {
        return super.age_in_human_years() * 7;
    }
}
```

A child species inherits the parent's definitions. Declaring an action or function with the same name and signature provides a child implementation. Use `invoke` to call the parent's procedure and `super.action_name()` to call a parent function that returns a value.

Skills declared by a parent species are inherited by its child species as well.

## Include child species in a query

A species population refers to agents of that species. To query agents of a species and its descendants together, use `of_generic_species`:

```gaml
list<agent> all_animals <- agents of_generic_species animal;
```

[//]: # (endConcept|inheritance)
