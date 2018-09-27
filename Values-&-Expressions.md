XXPaper has two sorts of references:

- Value references

and:

- Expressions

Value references have the general form of ${name/key} and cause XXPaper to look for that value elsewhere in the configuration.  Values references are used to refer to a value defined somewhere else.

Expressions have the general form of $[expression_here] and cause XXPaper to process the expression as a fragment of Python.  Expressions are most commonly used to do simple arithmetic or to call utility functions provided by XXPaper.

The two forms can be mixed.  All value references will be expanded and substituted first (possibly recursively), then all expressions (also possibly recursively).  The final resulting value will then be processed in the game template.

