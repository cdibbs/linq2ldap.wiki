There are several ways to create models. Your models can all inherit from `Entry`, which includes a Properties bag and DN property for you, or they can implement `IEntry`. Since the Properties bag will contain all loaded attributes, the other fields should be regarded as convenience aliases. They can be used in `Expressions` along with `Properties[key]` references.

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
    }
}
```

## Mapper Overrides

You can inherit from and override elements of our MapperProfile.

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

## Getters

This is not recommended, but in a pinch, it can work while debugging. If you inherit from Entry,
you will have access to a Properties bag.

```c#
using Linq2Ldap.Models;

namespace MyApp {
    public class MyModel: Entry {
        public object Mail => Properties["mail"][0];
    }
}
```


