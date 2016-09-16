[Build Errors](#build-errors)<br>
[Database Logic Errors](#database-logic-errors)<br>
[CSharp Specific Errors](#csharp-specific-errors)

## Build Errors

[CBL-BLD0001](#cblbld0001)<br>
[CBL-BLD0002](#cblbld0002)<br>
[CBL-BLD0003](#cblbld0003)

<a name="cblbld0001"></a>
**CBL-BLD0001** - Tokenizer native library not present, full text search will not be available!
- The native support libraries for performing full text searching are not present.  They either need to be built or downloaded.  Relevant scripts are located in the root directory of the repo (`build-native` / `download-native`)

<a name="cblbld0002"></a>
**CBL-BLD0002** - CBForest-Interop native library not present, cannot build ForestDB storage engine!
- The native support libraries for the ForestDB storage engine are not present.  They either need to be built or downloaded.  Relevant scripts are located in the root directory of the repo (`build-native` / `download-native`)

<a name="cblbld0003"></a>
**CBL-BLD0003** - CCustom SQLite native library not present, cannot build Custom SQLite storage engine!
- The native support libraries for the Custom SQLite storage engine are not present.  They either need to be built or downloaded.  Relevant scripts are located in the root directory of the repo (`build-native` / `download-native`)

## Database Logic Errors

[CBL-DB0001](#cbldb0001)

<a name="cbldb0001"></a>
**CBL-DB0001** - Upgrades from ForestDB to SQLite are not supported
- An existing ForestDB style database was opened with the SQLite storage engine specified in the options.  SQLite style databases may be upgraded to ForestDB, but not vice-versa.

## CSharp Specific Errors

[CBL-CS0001](#cblcs0001)<br>
[CBL-CS0002](#cblcs0002)

<a name="cblcs0001"></a>
**CBL-CS0001** - No implementation found for SQLite storage
- This error can only occur when building from source.  Due to the way storage engines are handled in Couchbase Lite .NET, there must be at least one implementation registered for a given storage engine.  This error indicates that no such storage engine was registered for SQLite style databases.  Ensure that you have a project reference to either `storage.systemsqlite`, `storage.sqlcipher` or `storage.customsqlite` included in your application.  Note that on iOS, you must explicitly make a call to `Couchbase.Lite.Storage.SystemSQLite.Plugin.Register()` in addition to adding the reference to gain the default behavior, or it will be stripped out by the .NET compiler before it makes it into the iOS application.  Other platforms will attempt to load it through reflection.  

<a name="cblcs0002"></a>
**CBL-CS0002** - No implementation found for ForestDB storage
- Due to the way storage engines are handled in Couchbase Lite .NET, there must be at least one implementation registered for a given storage engine.  This error indicates that no such storage engine was registered for ForestDB style databases.  ForestDB support is not included by default in Couchbase Lite .NET, but can be added in one of two ways.  If using Nuget, add the `Couchbase.Lite.Storage.ForestDB` package.  If building from source, add a project reference to the `storage.forestdb` project included in your application.  In addition, you must register the plugin with a call to `Couchbase.Lite.Storage.ForestDB.Plugin.Register()`.