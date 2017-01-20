### Note: For the 2.0 implementation onwards, see [this page](https://github.com/couchbase/couchbase-lite-net/wiki/LINQ-v2/)

## LINQ

LINQ support is here!  Here is a bit of a primer on what you can do.  Couchbase Lite uses map/reduce queries, and mapping and reducing goes well with the following keywords:

* `Where`: Choose which documents get mapped at all
* `Select`: Choose what gets emitted as part of the map
* `Aggregate`: Specify how to reduce

The others are incidental, and there is likely some bugs because implementing a LINQ provider is a gigantic challenge because of how abstract and loosely typed everything is. 

## Mapping so far

These are the keywords I have explicitly looked for.  If I haven't explicitly implemented something then you will get a `NotSupportedException` because I feel that doing this will reveal what a user can do and what they cannot faster than simply ignoring it and returning possibly incorrect results.  With that in mind, all the following are implemented in the following way:

* `Select`: This will choose what gets emitted to the view's index
* `Where`: This will filter documents as part of the map function, and won't emit things that don't meet the criteria
* `OrderBy` / `OrderByDescending` : This will sort the query results *after* the query has been run
* `Reverse` : This will set the query to run in reverse (*before* it is run)
* `Skip` : This will set the query to skip this many documents (they will not be materialized)
* `Take` : This will set the query to limit itself to this many documents (the rest will not be materialized)
* `Aggregate` : This will set the query reduce function

## Details about implementation

LINQ expressions are not run until they are enumerated, and thus every chain call creates an expression tree that must be evaluated upon enumeration.  This presents a unique problem for map reduce because there needs to be a deterministic way of getting the same map and reduce function and its persisted results for a given expression tree.  I have decided that at the core, map/reduce consists of two things: `Select` and `Where`.  So the view will be assigned a hash ID which will be the SHA1 of the source code of those functions, and it will be saved in the views table as `linq_<sha1>`.  This means that if you change the source code of either of those, the previous results will be considered invalid and a new view will be created.  Changing any of the other keywords (aside from the two mentioned) will not have this effect.

## Example

I create 10 documents `{"testName":"testDatabase","sequence":0}` ... `{"testName":"testDatabase","sequence":9}` and 1 "stray" document `{"foo":"bar"}`

```c#
database.AsQueryable().Select(x => x.Key)

from row in database.AsQueryable()
            select row.Key
```
This will create an all documents query and return the "key" (which in the case of an all docs query is the document ID)

```c#
database.AsQueryable()
    .Where(x => x.DocumentProperties.ContainsKey("testName"))
    .Select(x => x.DocumentProperties["sequence"])

from row in database.AsQueryable()
            where row.DocumentProperties.ContainsKey("testName")
            select row.DocumentProperties["sequence"]
```

This will only take documents that have the property `testName` (and not the "stray") and output their "sequence" property.  The result will be 0, 1, 2, 3, 4, 5, 6, 7, 8, 9.  Tack on a `Reverse` (either after the `Where` or after the `Select`) and it will be 9, 8, 7, 6, 5, 4, 3, 2, 1, 0.

```c#
database.AsQueryable()
    .Where(x => x.DocumentProperties.ContainsKey("testName"))
    .OrderBy(x => x.DocumentId)
    .Select(x => x.DocumentProperties["sequence"])

from row in database.AsQueryable()
            where row.DocumentProperties.ContainsKey("testName")
            orderby x.DocumentId
            select row.DocumentProperties["sequence"]
```

This will sort the above query by document ID (not terribly useful, but possible).  The results will be different depending on what document ID the document gets assigned.  `OrderByDescending` will sort in reverse.  

```c#
database.AsQueryable()
    .Where(x => x.DocumentProperties.ContainsKey("testName"))
    .Skip(5)
    .Take(2)
    .Select(x => x.DocumentProperties["sequence"])

// No query syntax equivalent
```

As you can imagine, this will output 5, 6.  The position of the Skip and take doesn't matter since it won't be evaluated in strict order.

```c#
database.AsQueryable()
    .Where(x => x.DocumentProperties.ContainsKey("testName"))
    .Select(x => x.DocumentProperties["sequence"])
    .Aggregate((x, y) => x + y)

// No query syntax equivalent
```

This will create a reduce function the will sum the sequence numbers.  The result of this is 45.

## Caveats
* All of these results are persisted which means that as documents are added only the new documents need to be evaluated for any given query.  One potential problem is if the expression tree calls an outside function and the outside function is changed.  The expression tree will not reflect this change.  `AsQueryable()` takes an option "version" argument to combat this problem.  Any change in this (default is "1") will result in the index being erased and the view results recalculated.

* For the time being selecting or reducing document revision IDs is not supported (you must cast them to a string first)