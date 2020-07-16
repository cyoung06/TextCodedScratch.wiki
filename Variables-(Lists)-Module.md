# Variables Module

Variables module contains blocks defined in variables tab

Variables module can be imported via 

```
Require "Variables";
```

## Defined Functions

`List::get(variable: VariablePointer, index: Text)` : get `index`th element of `variable` (more of list) (Expression only)

`List::show(variable: VariablePointer)` : show list `variable`

`List::deleteIndex(variable: VariablePointer, index: Text)` : delete `index`th element from `variable` list -> index can be "last" for last element

`Variables::show(variable: VariablePointer)` : show variable `variable`

`List::getSize(variable: VariablePointer)` : get size of list `variable` (Expression only)

`List::contains(variable: VariablePointer, element: Text)` : check if list `variable` contains `element` (Expression only)

`Variables::hide(variable: VariablePointer)` : hide variable `variable`

`List::deleteAll(variable: VariablePointer)` : delete all elements from list `variable`

`List::indexOf(variable: VariablePointer, element: Text)` : get index of `element` in list `variable` (Expression only)

`List::hide(variable: VariablePointer)` : hide list `variable`

`List::add(variable: VariablePointer, element: Text)` : add `element` to list `variable`

`List::set(variable: VariablePointer, index: Text, element: Text)` : set `index`th element of list `variable` to `element`

`List::insert(variable: VariablePointer, index: Text, element: Text)` : insert `element` at `index` of list `variable`

## Defined Events

N/A
