# Filter Parser
Just as this library can translate Expressions to LDAP filter strings, it can also parse LDAP filter strings back into Expressions.

```c#
var filter = "(&(email=*@example.com)(name=john*doe))";
var parser = new LdapFilterParser();
var expr = parser.Parse<Model>(filter);
// result: (Model m) => m["email"].Matches("*@example.com") && m["name"].Matches("john*doe");
```

The parser is pretty basic, at the moment. It should be able to parse anything, but it does not infer a best-fit extension method like `EndsWith` or `Contains`. Instead, it always uses `Matches` or the comparison operators, as appropriate. It also can't yet match custom model properties, but only references them by key.