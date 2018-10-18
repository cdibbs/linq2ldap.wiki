### `bool Matches(this string val, string expr)`

Emulates an LDAP match. The explicit parameter, `expr`, can be any string that would be used on the right-hand side of an LDAP `=` filter.

```c#
                                                // Compiled results:
(Model m) => m.SomeProp.Matches("*");           // (someprop=*)
(Model m) => m.SomeProp.Matches("555-*");       // (someprop=555-*), same as .BeginsWith("555-")
(Model m) => m.SomeProp.Matches("abc*jkl*xyz"); // (someprop=abc*jkl*xyz)
```

To provide for custom types, you can also subclass one of the BaseLDAP* classes which have the following
overloads available:

```c#
bool Matches<T, U>(this BaseLDAPManyType<T, U> source, string pattern)
   where T: IComparable
   where U: class, IConverter<List<T>>;
bool Matches<T>(this BaseLDAPType<T> source, string pattern)
   where T: IComparable;
```

The author of this library apologizes for implementing this as an extension method. However, in this case, it is justified, since we want the method to work even when the instance is null (say, for an existence check).

### `bool IEntry.Has(string propName)`

```c#
(Model m) => m.Has("somecustomprop");

// Compiled result: (somecustomprop=*)

```

This is synonymous with `.Matches("*")` and is an existence check.

### `bool Approx(this string source, string pattern)`

Performs an LDAP `~=` approximate match.

```c#
(Model m) => m.Mail.Approx("a value*of some kind");

// Compiled result: (mail~=a value*of some kind)

```

To provide for custom types, you can also subclass one of the BaseLDAP* classes which have the following
overloads available:

```c#
bool Approx<T, U>(this BaseLDAPManyType<T, U> source, string pattern)
            where T: IComparable
            where U: class, IConverter<List<T>>;
bool Approx<T>(this BaseLDAPType<T> source, string pattern)
            where T: IComparable;
```