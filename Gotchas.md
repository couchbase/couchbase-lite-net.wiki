#Listener on Windows

You cannot create a CouchbaseLiteServiceListener on Windows without first authorizing the URL as an admin.  Run this command as an Administrator:

`netsh http add urlacl url=http://*:<PORT_YOU_CHOOSE>/ user=<DOMAIN>\<username>`

In my case for running unit tests I was choosing port 59840 and my username is borrrden (no domain) so it became this:

`netsh http add urlacl url=http://*:59840/ user=borrrden`

Don't forget the slash at the end of the URL or you will get an incorrect parameter error.

#Manager object on Unity3D

Due to the way the Unity3D runtime works, manager cannot automatically get a path to use on mobile devices for saving databases and such.  In newer versions of Couchbase Lite you can specify a SharedInstance for Manager, or you can create one yourself each time but it needs to use a writeable path, such as `Application.persistentDataPath`

e.g. `var manager = new Manager(Application.persistentDataPath, ManagerOptions.Default)`.

If you do not do this, it will work on desktop platforms but mobile will fail with an UnauthorizedAccessException.

#Mono 4.x

Couchbase Lite cannot compile under Mono 4.x yet, there seems to be an issue with MSBuild extensions.