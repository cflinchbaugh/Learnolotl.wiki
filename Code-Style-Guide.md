# Core Value
The most readable code.

## Core Value Explored
The code is expected to perform well, but performance is not the primary focus.  It should be maintainable above all else, this means any mid-level JavaScript developer should be able to digest any portion of the codebase and confidently interpret and/or alter it without fear.

# Code Conventions
* Variables are expected to be ES6+ in nature: `let` or `const`, not `var`
* camelCased function names
* Single responsibility functions, functions call private helper function (prefixed with an underscore) where necessary
* Components should generally be broken down to include a Container (with all logic, including connecting to the Redux Store) and a Presentation (which is purely for styling purposes)
* Components should style only themselves, therefore margins should be applied in a Molecule (a component with the purpose of connecting two or more smaller components; ex: DeckNavigation)
## Code Commenting
* Comments exist to describe _why_ code is the way it is
* Comments are rarely necessary to describe _what_ code does, that is the purpose of function names.  If a function is too complex to be described by a function name, it likely should be broken down into multiple functions
* Comments should be written any time code appears to be counter-intuitive or overly complex

# Unit Testing
Unit Testing is not to be confused with Integration Testing.  Unit Testing focuses on a single piece of the application, generally a single function but also the rendered piece (as seen in the snapshot).

## Strategy
* v1.0 Unit Testing covers Snapshot testing
* Going forward, unit-testing functions is desired