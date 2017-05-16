Assume that all values have an implicit (or explicit) tag (or set of tags) attached to them that indicates which properties that value, or that object which it identifies, has.

So at compile-time we basically have a dynamically typed programming language.

Then add constraints that tells the compiler to eliminated that tag in regions where performance matters. Then we have a static typed programming language at run time, where it matters.

Also, if the tag is implicit, then we have a dependently typed language at compile time, but maybe not at runtime.

I should map this out somehow...
