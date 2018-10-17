### `bool Matches(this string val, string expr)`

The explicit parameter, `expr`, can be any string that would be used on the right-hand side of an LDAP `=` filter.

```c#
(Model m) => m.SomeProp.Matches("*");           // (someprop=*)
(Model m) => m.SomeProp.Matches("555-*");       // (someprop=555-*), same as .BeginsWith("555-")
(Model m) => m.SomeProp.Matches("abc*jkl*xyz"); // (someprop=abc*jkl*xyz)
```

The author of this library apologizes for implementing this as an extension method. However, in this case, it is justified, since we want the method to work even when the instance is null (say, for an existence check).