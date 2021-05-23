The Fluent API allows you to write shorthand rules and definitions.

Some Notes:

By default sequence and alternative parsers are _reused_.  For example, the following:

```c#
Parser first = "hello" & Terminals.WhiteSpace;
Parser second = "there";

Parser top = first & second | first;
```

first will be _reused_ as there's no way to know that it is defined as a secondary parameter, so `first == second` which defines a grammar that isn't what you might expect.

So, when using parsers multiple times you need to use `Named()` or `Separate()` to specify that it is a distinct part of your grammar.  For example, this is the correct way to write this:

```c#
Parser first = ("hello" & Terminals.WhiteSpace).Named("first");
Parser second = "second";

Parser top = first & second | first;
```