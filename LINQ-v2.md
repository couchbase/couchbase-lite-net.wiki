In the 2.0 API the way LINQ works in the backend is vastly different and more efficient than in 1.x.  This shouldn't matter too much for users of Couchbase Lite but it means that the allowed methods in a LINQ query are going to be limited by what is supported by LiteCore (more details on all of this at the end for the curious)

So far the "where" keyword is being worked on

Here is a list of approved "where clause" methods (subject to change and lots of addition until release):
- All(Func<T, bool>) (LINQ extension)
- Any(Func<T, bool>) (LINQ extension)
- String.Contains
- <numeric>.Between(x, y) (Couchbase extension)
- string.IsRegexMatch(string) (Couchbase extension)
- AnyAndEvery(Func<T, bool>) (Couchbase extension)
- Count / Count() (IList property / IEnumerable extension)
- First() (IEnumerable extension)
- Last() (IEnumerable extension)

In addition, you can compare members (properties) of each class with mathematical operators:
- =
- !=
- >
- >=
- <
- <=

If you use an API not in this list then it may work, but more likely it will throw a NotSupportedException.  I feel it is important to fail quickly with these kinds of queries.  That will make it easier to file issues about it.

---
## Details About Implementation

In 1.x the LINQ implementation was fairly simply.  It just take the inputs and ran them through the callbacks for map and reduce.  However, starting with 2.0 we will not use map and reduce anywhere but rather query directly onto the DB.  One of the keys to making this fast is not instantiating objects unless we need to.  This means that we immediately lose LINQ methods since there are no objects to operate on.  Instead Couchbase Lite will parse the LINQ query and translate it into a [query string for LiteCore](https://github.com/couchbase/couchbase-lite-core/wiki/JSON-Query-Schema).  This will allow querying on the data set without any deserialization meaning that it will jump directly to the bytes needed and deserialize them on the fly when using queries.  The obvious downside is that clever LINQ queries will fail to be translated and thus panic.  However this may be mitigated by the LINQ engine reductions and other clever optimizations both in .NET and in Couchbase Lite as needed.  The only real way to make it robust is to test it against lots of different queries.