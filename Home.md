## Table of Contents

* [Code Reuse and Testing](Code-Reuse-And-Testing)
* [Development Setup](Development-Setup)
* [Expression Transpiler](Expression-Transpiler)
* [Filter Methods](Filter-Methods)
* [Filter Parser](Filter-Parser)
* [Models](Models)

## A note about two-way translation
This library has the ability to translate between Expressions and LDAP filter strings in both directions. 100% of LDAP filter strings should parse into valid Expressions. However, only a reasonable (and fairly intuitive) subset of Expressions translate into filter strings. This is also the way it is with, for example, EntityFramework, when it translates them into SQL.

C# Expressions are very feature-rich and translating every possible method call and extension would be impractical, at the very least. If you stick to basic substring extension methods, comparisons, logical operators, value accessors, and constants, you should be okay. Please see the above wiki links for more info.