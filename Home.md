## Table of Contents

* [Code Reuse and Testing](Code-Reuse-And-Testing)
* [Development Setup](Development-Setup)
* [Expression Transpiler](Expression-Transpiler)
* [Filter Methods](Filter-Methods)
* [Filter Parser](Filter-Parser)
* [Models](Models)

## A note about two-way translation
This library can translate in both directions between Expressions and LDAP filter strings. However, you'll need to be careful with what you put in your LINQ Expressions. They are very feature-rich and translating every possible method call and extension would be impractical, to say the least.

Supported examples would include: comparisons, logical operators, variables, constants, and substring extension methods.

Unsupported examples would include: arbitrary method calls, arithmetic operators, and uncommon string extensions.

If you need any of the above, consider whether their resulting values could be obtained outside of the Expression. The ternary operator can be translated like so:

e => e["a"] == "one" ? e["b"] == "two" : e["c"] == "three";

e => (e["a"] == "one" && e["b"] == "two") || (e["c"] == "three" && e["b"] != "two");