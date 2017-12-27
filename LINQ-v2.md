The LINQ implementation has been deferred because of the architectural delay of modeled documents, which is a prerequisite for LINQ since without it the implementation doesn't make sense.  This page is for notes about modeled documents and LINQ:

LINQ is based around having a model type which can be queried from an arbitrary data source that implements a specific interface.  For example

```
IEnumerable<string> query = from s in names 
                               where s.Length == 5
                               orderby s
                               select s.ToUpper();
```

Will return a collection of strings.  The prerequisite here is that there is a data source capable of querying and returning strings.  Currently a Couchbase Lite database returns an arbitrary container class that has keys and values inside and so there needs to be support for a generic type of Document that knows what kind of class it is representing, or at least can be converted to one so that the end return result can be that type (i.e. model).

Here are a list of things to consider when making the implementation:

1. If the underlying data source has no schema or type, how can different types of data be differentiated for a query?  A "contains key" check for each key of the model?  Don't check, and simply reinterpret the data?

2. What class should represent the "modeled" document type?  Should Document and MutableDocument be reused?  If so what will the effect of the get and set functions of IDictionary and IMutableDictionary have?

3. If a document has a model attached to it, what happens if that model is then altered before save?  