This page exists to help order the thoughts about the future direction of the Linq2Ldap* libraries. We've
ordered the lists according to some rough combination of dependency, utility, and priority. Hard dependencies
are noted.

## Parser and Compiler enhancements
1. Both the Parser and Compiler should accept an options bag for, e.g., which RFC, what to
   do with casing, filter extensions, simplify and/or chains, accept canonical true/false,
   eliminate canonical true/false, etc.
2. ModelCreator should accept an options bag for, e.g., what to do with primitive fields,
   whether and which attributes to use to identify LDAP model properties, how to handle
   attribute casing, etc.
3. ModelCreator should be extended to deal with common types: Guid, DateTime, int, long, string. It should accept
   an option to provide more type handlers.
4. (Hard dep #3) ModelCreator should be able to work with an LdapList<T> of any type, T. The
   current solution, e.g., extend from BaseLdapManyType<,> is inelegant. It should implement
   IComparable for local sorting.
5. LdapField should accept more options, like overriding case sensitivity.
6. Done. ~~Implement the [three most recent standards][stdslist] for LDAP filter strings
   and provide an option to switch between them.~~
   - RFC 1558 (ignored) - original recommendation.
   - RFC 1960 - first recommendation supported by this library.
   - RFC 2254 - adds filter extensions and improves escaping.
   - RFC 4515 (latest) - this is about URL-compatibility.
7. (Hard dep #6) Implement local processing for filter extensions, including match rules.

## Linq2Ldap.Protocols
1. Wrap options portion of native API to make it possible to use property selectors instead of strings.

## Linq2Ldap
1. Wrap options portion of native API to make it possible to use property selectors instead of strings.

[stdslist]: http://www.selfadsi.org/ldap.htm