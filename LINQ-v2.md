The LINQ implementation has been deferred because of the architectural delay of modeled documents, which is a prerequisite for LINQ since without it the implementation doesn't make sense.  This page is for notes about modeled documents and LINQ:

LINQ is based around having a model type which can be queried from an arbitrary data source that implements a specific interface.  For example

```
IEnumerable<string> query = from s in names 
                               where s.Length == 5
                               orderby s
                               select s.ToUpper();
```

Will return a collection of strings.  The prerequisite here is that there is a data source capable of querying and returning strings.  Currently a Couchbase Lite database returns an arbitrary container class that has keys and values inside and so there needs to be support for a generic type of Document that knows what kind of class it is representing, or at least can be converted to one so that the end return result can be that type (i.e. model).

Here is a result of my experimentation, and what I expect the LINQ implementation to support initially.

# LINQ Function mapping

| LINQ Method   | Support       |
| ------------- | ------------- |
| Aggregate     | Not Supported |
| All           | Where: `where x.ArrayProperty.All(predicate)`  |
| Ancestors     | Not Supported |
| Any           | Where: `where x.ArrayProperty.Any(predicate)`  |
| Append        | Not Supported |
| AsEnumerable  | Not Supported (doesn't make sense) |
| AsParallel    | Not Supported |
| Aggregate     | Not Supported |
| Average       | Select: `(select x.Number).Average()` |
| Cast          | Not Supported |
| Concat        | Not Supported |
| Contains      | Where: `where x.StringOrArrayProperty.Contains(item)` |
| CopyToDataTable | Not Supported |
| Count         | Select / Where: `(select x).Count()` / `where x.ArrayProperty.Count() > 0` |
| DefaultIfEmpty | Not Supported |
| DescendentNodes | Not Supported |
| Descendants   | Not Supported |
| Distinct      | Select: `(select x.Number).Distinct()` |
| ElementAt    | Select / Where: `select x.ArrayProperty.ElementAt(0)` / `where x.ArrayProperty.ElementAt(0) > 0`|
| Elements     | Not Supported |
| Except     | Not Supported |
| First     | Select / Where: `select x.ArrayProperty.First()` / `(select x).First()` / `where x.ArrayProperty.First() == 0` |

TO BE CONTINUED