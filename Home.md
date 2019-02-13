## Table of Contents

* [Code Reuse and Testing](Code-Reuse-And-Testing)
* [Development Setup](Development-Setup)
* [Expression Transpiler](Expression-Transpiler)
* [Filter Methods](Filter-Methods)
* [Filter Parser](Filter-Parser)
* [Models](Models)

## A note about two-way translation
This library can translate in both directions between Expressions and LDAP filter strings. However, you'll need to be careful with what you put in your LINQ Expressions. They are very feature-rich and not everything can be practically translated (as with EntityFramework and other LINQ providers).

**Supported examples include:** comparisons, logical operators, variables, constants, and substring extension methods.

**Unsupported examples include:** arbitrary method calls, arithmetic o (+, -, etc)perators, and uncommon string extensions.