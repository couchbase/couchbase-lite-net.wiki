## Overview

The `Log` class methods take a `tag` value as the first parameter. This is generally the name of the class. Nearly every class has a `Tag` constant privately defined, making this easy. The remainder of the parameters will vary by the particular method intended, but generally consist of the string beginning with the either the name of the calling method, output some data, log a sending/receiving of a message by an object, or not state changes.

## Highlights

* **Log.D**: High level application events. Filtering to just this level should result in compact and thorough understanding of how Couchbase Lite is behaving. For example: `Log.D(Tag, "Opening SQLite database connection.");`

* **Log.E**: Errors. Generally speaking, you'll be passing in the exception object along with a message giving context. For example: `Log.E(Tag, "Stopped was unable to access blah.", ex);`

* **Log.W**: Warnings. Indicate conditions which do not meet general expectations of Couchbase Lite behavior. If there is a possibility that the user is not using Couchbase Lite correctly, suggest better alternatives in the message. Example: `Log.W(Tag, "Large document detected. Consider breaking nested collections/objects into their own documents.");`

* **Log.V**: Verbose. For problems requiring more information to understand. Seldom enabled, but especially chatting logging calls are good candidates. These include log statements inside loops which iterate through more than a few items, output of configuration values, and SQL statements. Example: `Log.V(Tag, "SQLite Configuration variable: THREADSAFE=1");`