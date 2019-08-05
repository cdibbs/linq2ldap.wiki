The Linq2Ldap.Core library upon which Linq2Ldap and Linq2Ldap.Protocols are built can translate Expressions into LDAP filter strings. That is, given an `Expression<Func<T, bool>>`, the transpiler will output an [RFC 4515] (or [2254]/[1960]) filter string. Like many LINQ providers, this transpiler implements only the subset of LINQ relevant to the destination language. This document provides an overview of the supported features within that subset.

## Operators

Translation Table

| LINQ    | LDAP         | English
|---------|--------------|---------
|  &&     |  (&(a)(b))   | Logical And
|  \|\|   |  (\|(a)(b))  | Logical Or
|  !      |  (!(a))      | Not
|  <      |  (!(a>=b))   | Less than*
|  >      |  (!(a<=b))   | Greater than*
| <=      |  (a <= b)    | Less than or equal
| >=      |  (a >= b)    | Greater than or equal
| ==      |  (a = b)     | Equal
| !=      |  (!(a=b))    | Not equal
|[methods]|  (a ~= b)    | Approximately equal
|[methods]|  (a = abc*)  | Matches pattern
|[methods]|  (a = *)     | Exists

For unsupported operators (denoted with [methods]), there are several ways to achieve the
desired LDAP expression. For example, an existence check can be done with
`model.prop.Matches("*")` or `model.Has("prop")`.

**\*** The strictly greater-than and less-than operators don't exist in RFC 1960. Hence, we emulate them
by negating the opposite non-strict operator.

## Methods

Arbitrary method calls within Linq2Ldap Expressions are not permitted, with exception to the methods documented
on the [Filter methods][methods] page. If you only want to retrieve a value from a method, do so outside of the Expression and assign it to a variable. Access the variable within the Expression.

## Property/Attribute references

LDAP properties can be referenced in three ways:

**1.** An indexer on the model deriving from IEntry.

```c#
(Model m) => m["somecustomprop"] == "something";
```

**2.** An alias you define on a custom model. In this case, you will need to use the `LDAPField` property attribute
in order to give the appropriate alias to the transpiler.

```c#
(Model m) => m.SomeCustomProp == "something";
```

**3.** Using the Properties bag directly.

```c#
(Model m) => m.Properties["somecustomprop"] == "something";
```

## Value accessors

Strings, chars, and integer constants may be used within expressions. Likewise, variables defined in the outer scope
of the Expression may also be accessed.

```c#
// Invalid:
var expr = (Model m) => m.SomeProp == Math.sqrt(400);

// Valid:
var b = Math.sqrt(400);
var expr = (Model m) => m.SomeLDAPIntProp == b;
var expr2 = (Model m) => m.SomeLDAPIntProp == 20;
var expr3 = (Model m) => m.SomeOtherProp == "something";
```

## Canonical true/false
Some LDAP implementations define a constant true and false as `(&)` and `(|)`, respectively. This is often useful for programmatic query building. For this reason, we support the true and false constants in Linq2Ldap.

```c#
var expr = (Model m) => true; // result: "(&)"
var expr = (Model m) => false; // result: "(|)"
```

Here is how you might use that for query building with the Specification pattern.

```c#
var spec = Specification<Model>.True;
for (var i=0; i<parts.Length; i++) {
    var p = parts[i];
    spec = spec.And(m => m["email"].Contains(p));
}
```

Please keep in mind that, since some implementations don't support canonical true/false, if you use it, you lose portability. You can of course avoid that by instead starting your specifications with the first term of your loop.

[RFC 4515]: https://tools.ietf.org/html/rfc4515
[2254]: https://tools.ietf.org/html/rfc2254
[1960]: https://tools.ietf.org/html/rfc1960
[methods]: filter-methods