The general form of a value reference is `obj/key`, a request for the value of key`for object `obj (within an implicit resolution context).  There are two exceptions to the general form:

1. colour/set/name -- a spacial case (first token is "colour") that overrides the current `klass` context 

2. `obj/.`


A value reference happens within a context.  In its largest form the context consists of a klass, a name, a typ, and N.

- klass: The broadest type of class of the things being rendered.  eg "company", "train", "marker" etc.
- name: The name of the individual item being rendered, the specific instance of the klass.  For instance the name of the company, or train.
- typ: Sometimes there are multiple things within a given name and klass.  For instance there's a "company" klass, a specific company may have a name (eg "B&O"), and with that specific named company there is a charter, shares, tokens etc (the typs).  
- N: There are N shares for a given company, N trains of a given type etc.  This is the name of that specific one of those things (usually a number as a string, but it can be any unique string).

The context informs how XXPaper resolves value references.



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

Substituting the values of the context's klass, name, typ etc.  Each of the above list are checked in order and the first match taken as the value.  If that value includes a value reference or expression, then that is recursively resolved in the normal manner.

Slashes are used to indicate subkeys within dictionaries or associative arrays.  Thus AAA/BBB/CCC looks for a CCC value in BBB which is in AAA.

The above progression, essentially a search path, allows the 