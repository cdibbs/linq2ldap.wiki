There are several ways to create models. Your models can all inherit from `Entry`, which includes a Properties bag and DN property for you, or they can implement `IEntry`. Since the Properties bag will contain all loaded attributes, the other fields should be regarded as convenience aliases. They can be used in `Expressions` along with `model[key]` references.

## Attributes

This is the recommended approach. All fields not marked with `[LDAPField]` will be ignored.
The others will use the attribute name to pull it from the Properties bag (also called Attributes)
and map according to whether its a `string[]` or `string`. If the latter, the first entry in the
Properties bag will be used.

```c#
using Linq2Ldap.Attributes;
using Linq2Ldap.Models;

namespace MyApp {
    public class MyModel: Entry {

        [LDAPField("mail")]
        public string Mail { get; set; }

        [LDAPField("alt-mails")]
        public LDAPStringList AltMails { get; set; }
    }
}
```

With respect to the second property, `AltMails`, using the type `LDAPStringList` will let you run LINQ Expressions over an array in the same way LDAP does:

```c#
(MyModel m) => m.AltMails == "one-of-them@example.com";
```

Notice how the `==` overload implicitly searches the list like its equivalent RFC 1960 filter: `(alt-mails=one-of-them@example.com)`. When compiled to a filter, that's exactly what the output would be.

## Mapper Overrides

If you want to do more advanced model mappings, you can also inherit from and override elements of our MapperProfile.

```c#
namespace Linq2Ldap.IntegrationTest.RemoteFilterEvaluation {
    public class MyMapperProfile<T>: MapperProfile<T>
        where T: class, IEntry
    {

        public MyMapperProfile(): base() {
            // Your overrides

        }
    }
}
```

```c#
using AutoMapper;
using AutoMapper.EquivalencyExpression;

// ...

var myMapper = new MapperConfiguration(cfg => {
   cfg.AddProfile<MyMapperProfile<T>>();
   cfg.AddCollectionMappers();
).CreateMapper();
var searcher = new LinqDirectorySearcher<T>(Entry, myMapper);
```


