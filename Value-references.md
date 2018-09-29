The general form of a value reference is ``obj/key``, a request for the value of key`for object `obj` within an implicit resolution context.   

In its largest form the context consists of a klass, a name, a typ, and an N.

- `klass`: The broadest type of class of the things being rendered.  eg "company", "train", "marker" etc.
- `name`: The name of the individual item being rendered, the specific instance of the klass.  For instance the name of the company, or train.
- `typ`: Sometimes there are multiple things within a given `name` and `klass`.  For instance there's a "company" `klass`, a specific company may have a `name` (eg "B&O"), and with that specific named company there is a charter, shares, tokens etc (the `typ`s).  
- N: There are N shares for a given company, N trains of a given type etc.  This is the name of that specific instance of the `typ` of `name` thing as a member of the `klass` (usually a number as a string, but it can be any unique string).

Note that in some contexts only some of the fields of the context will be populated.  For instance trains have a `klass` and a `typ` but not a `name`.

To resolve a value reference, XXPaper queries the following keys in order:

-  {klass}/index/{name}/{typ}/index/{n}/_/{obj}_{key}
-  {klass}/index/{name}/{typ}/index/{n}/{obj}/{key}
-  {klass}/index/{name}/{typ}/_/{obj}_{key}
-  {klass}/index/{name}/{typ}/{obj}/{key}
-  {klass}/index/{name}/_/{obj}_{key}
-  {klass}/index/{name}/{obj}/{key}
-  {klass}/{typ}/index/{n}/_/{obj}_{key}
-  {klass}/{typ}/index/{n}/{obj}/{key}
-  {klass}/{typ}/_/{obj}_{key}
-  {klass}/{typ}/{obj}/{key}
-  {klass}/index/{n}/_/{obj}_{key}
-  {klass}/index/{n}/{obj}/{key}
-  {klass}/_/{obj}_{key}
-  {klass}/{obj}/{key}
-  user/{obj}/{key}
-  xxpaper/{obj}/{key}
-  DEFAULT/{obj}/{key}
-  DEFAULT/{key}

Slashes are used to indicate sub-keys.  Thus AAA/BBB/CCC looks for a CCC value in BBB which is in AAA.

Substituting the context's klass, name, typ etc into the keypath, each of the above list are checked in order with the first match taken as the value.  If that value includes a value reference or expression, then that is recursively resolved in turn in the above manner and using the same context.