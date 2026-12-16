---
title: "8. Choose cells using local conditions"
---


This step replaces random movement with a `choose_cell()` method. Prey select a neighboring cell with the most food. Predators select a neighboring cell containing prey when possible, otherwise they choose a neighboring cell at random.

## Define the method in the parent species

The parent species calls `choose_cell()` from its movement reflex and returns `nil` by default. Child species provide their own selection rule.

```gaml
species generic_species {
	vegetation_cell my_cell <- one_of(vegetation_cell);

	reflex basic_move {
		my_cell <- choose_cell();
		location <- my_cell.location;
	}

	vegetation_cell choose_cell() {
		return nil;
	}
}
```

## Select the prey's feeding cell

`with_max_of` returns the neighboring cell with the greatest `food` value.

```gaml
species prey parent: generic_species {
	vegetation_cell choose_cell() {
		return (my_cell.neighbors2) with_max_of (each.food);
	}
}
```

## Select a cell containing prey

The predator shuffles its neighboring cells, then chooses the first one that contains prey. If there is no such cell, it chooses any neighboring cell.

```gaml
species predator parent: generic_species {
	vegetation_cell choose_cell() {
		vegetation_cell my_cell_tmp <- shuffle(my_cell.neighbors2) first_with (!(empty(prey inside (each))));
		if (my_cell_tmp != nil) {
			return my_cell_tmp;
		}
		return one_of(my_cell.neighbors2);
	}
}
```

The [complete Predator–Prey model 8](https://github.com/gama-platform/gama/blob/main/gama.library/models/Tutorials/Predator%20Prey%20Tutorial/models/Model%2008.gaml) contains these methods with the inherited energy, feeding and display behavior.
