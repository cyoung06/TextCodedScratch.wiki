# StringUtils Module

StringUtils module contains few string related blocks in operators tab and few user-defined functions.

StringUtils module can be imported via 

```
Require "StringUtils";
```

## Defined Functions

`StringUtils::subString(string: Text, start: Text, end: Text)` : get substring of `string` from `start` to `end`. 

`StringUtils::subString("applemango",3,6)` returns "lem"

`StringUtils::contains(string: Text, search: Text)` : check if `string` contains `search` does not check the case of string because that's how scratch 
 works(Expression only)

`StringUtils::getLengthOf(string: Text)` : get length of `string` (Expression only)

`StringUtils::indexOf(string: Text, find: Text)` : index of `find` in `string`. 

`StringUtils::getLetterOf(string: Text, index: Text)` : get `index`th letter of `string` (Expression only)

## Defined Events

N/A