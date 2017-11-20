## Overview

Starting in Couchbase Lite .NET 1.3, logging will be more customizable.  Logs are now broken down into domains.  The verbosity of domains is customizable via the static `Log` class.  The existing public `Log` mechanisms will still exist for writing logs from outside the library, but they may be deprecated in the future.  Additionally, there is a log scrub sensitivity level to prevent sensitive data from leaking into the logs.  The default logging setup will output everything to `Trace` so that any trace listeners can pick up the log messages and do as they wish with them (including redirect to console and/or file).

## Log Output Levels

* **D (Debug)**: High level application events. Filtering to just this level should result in compact and thorough understanding of how Couchbase Lite is behaving.  These are not output in release builds.

* **E (Error)**: Generally speaking, when an exception is thrown that could potentially bring down the application it is logged at this level.  In most cases, this will mean either the environment the library is running in is very unusual (write access denied, bad SQLite build installed on the system, etc) or there is a bug in the library that deserves a bug report on GitHub.

* **W (Warning)**: Indicate conditions which do not meet general expectations of Couchbase Lite behavior. If there is a possibility that the user is not using Couchbase Lite correctly, a better alternative could be suggested in the message.

* **I (Information)**: In general most logging will be done here.  This is just a normal entry for normal operation, or error states that are expected and handled.  

* **V (Verbose)**: Verbose. For problems requiring more information to understand. Seldom enabled, but especially chatting logging calls are good candidates. These include log statements inside loops which iterate through more than a few items, output of configuration values, and SQL statements.

## Log Domains (1.x only)

A list of all available domains is available via the `Log` class as `Log.Domains`.  On any domain, you can set the logging level.  The three logging levels are Base, Verbose, and Debug.  The base log level outputs Info, Error, and Warning messages.  The Verbose log level outputs Info, Error, Warning, and Verbose. The Debug log level outputs all levels (however, in a release build, Debug level is stripped).

You can specify an individual domain:

`Log.Domains.Database.Level = Log.LogLevel.Verbose`

You can also specify a group of domains:

`Log.Domains.Group(Log.Domains.Database, Log.Domains.Query).Level = Log.LogLevel.Verbose`

You can apply a level to all available loggers:

`Log.Domains.All.Level = Log.LogLevel.Verbose`

Or to all loggers *except* the given loggers:

`Log.Domains.Except(Log.Domains.Database).Level = Log.LogLevel.Verbose`

## Log Domains (2.x and beyond)

This functionality is now done via domain flags on the `Database.SetLogLevel` method.

## Disable Logging

If you want to disable logging for some reason, you can set `Log.Disabled` to `true`

## Custom Loggers

You can plug in your own output logic for Couchbase Lite logs using the `Log.SetLogger` API.  Implementations must conform to the `ILogger` interface.

**2.x**: The API is now `Log.AddLoggerProvider`.

## External Configuration (1.x only)

Still WIP, but there is now a facility for setting logging parameters via an app.config file *on Desktop platforms only* as in the following example:

```xml
<configuration>
  <configSections>
    <!-- The section name is important -->
    <section name="couchbaselite" type="Couchbase.Lite.Configuration.CouchbaseConfigurationHandler, Couchbase.Lite" />
  </configSections>
  <couchbaselite> <!-- The same as the name above -->
    <logging enabled="true"> <!-- default is true -->
      <domains>
        <!-- The key (e.g. Database, Query) is the domain -->
        <Database verbosity="verbose" />
        <!-- 'debug' is only valid for debug builds, will be the same as verbose in release -->
        <Query verbosity="debug" /> 
      </domains>
    </logging>
  </couchbaselite>
```