To build the unity project plugin files from source you must do the following:

Build the Couchbase.Lite.Unity project, it will contain 7 DLLs that you can use to target the standalone player. 6 of these DLLs are platform independent, but SQLitePCL.raw is platform dependent due to its native bindings. The one you find in the Unity project output will be the desktop version, so in Unity you must set it to only be imported for standalone. The iOS and Android versions are located in the vendor folder of Couchbase.Lite.Net35 (under SQLitePCL). Set those up to be imported only for iOS and Android respectively.

Furthermore, Windows doesn't come preinstalled with SQLite, so the native DLLs need to be deployed. The native sqlite3.dll files are also located in the above mentioned folder (sqlitex86 and sqlitex64 for x86/x64). Make sure those are imported in Unity only for their appropriate architecture.

Things to note: You must build with the Unity .NET 2.0 API compatibility level (subset will not compile, and will throw TypeInitializationExceptions and such). You can find this setting under the player settings of each player (it is a shared setting so if you change it once, it changes everywhere). You must also add this string to the AOT compilation options under the iOS player settings: nimt-trampolines=8096,ntrampolines=8096.  Furthermore, due to the way that Unity collapses its native plugins, this line is needed somewhere in your scripts to ensure that Windows can find the native sqlite3.dll files.

    #if UNITY_STANDALONE_WIN && !UNITY_EDITOR
        SQLitePCL.SQLite3Provider.SetDllDirectory (Path.Combine(Application.dataPath, "Plugins"));
    #endif

ソースからコンパイルするには以下の手順を行わなければなりません。

Couchbase.Lite.Unityというプロジェクトをビルドしたら、スタンドアロン・プレイヤーに使える７個のDLLが生成されます。その中の６個はプラットフォーム独立型ですが、ネイティブ・プラットフォーム関数を呼び出すためにSQLitePCL.rawはプラットフォーム依存になっています。Unityプロジェクトの出力フォルダーにあるのはデスクトップバージョンになります。iOSとAndroidバージョンはCouchbase.Lite.Net35のvendorフォルダーにあります（SQLitePCLというフォルダーに）。Unityの中で適切なインポート設定をしてください。

なお、Windowsの場合はSQLiteは入っていない可能性がありますので、ネイティブのsqlite3.dllも必要となります。以上に言ったフォルダーに存在します（sqlitex86とsqlitex64はx86とx64というプラットフォームになります）。

注意点：互換性設定をUnity .NET 2.0にする必要があります（.NET 2.0 Subsetではコンパイルできません。TypeInitializationExceptionなどが発生します。）。それぞれのプレイヤーの設定でこの設定を変更することができます（共通設定なので、１つのプレイヤーで変えたら全部変わります）。そして、iOSプレイヤーの設定でAOT Compilation Optionsにこれを追加する必要もあります：nimt-trampolines=8096,ntrampolines=8096。なお、Unityのフォルダー構成のためにWindowsの場合はスクリプトのこの行が必要になってきます：

    #if UNITY_STANDALONE_WIN && !UNITY_EDITOR
        SQLitePCL.SQLite3Provider.SetDllDirectory (Path.Combine(Application.dataPath, "Plugins"));
    #endif