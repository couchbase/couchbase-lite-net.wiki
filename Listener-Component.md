Using the Listener Component you can turn nearly any machine or device capable of running Couchbase Lite into a replication endpoint for another Couchbase Lite instance (the exception being Android devices running on an API level below Jellybean).  There are two stages to this process:  discovery and connection.

###Usage Notes

By default, the listener uses Wireless Zeroconfig (Bonjour) to advertise and discover services.  This means that Windows must have Bonjour installed for this to work (if you have iTunes installed, then you already have it.  If not, you can install iTunes or [this](https://support.apple.com/kb/DL999?locale=en_US)).  On Linux, you must make use of the support files in the src/ListenerComponent/Couchbase.Lite.Listener.Shared/vendor/Apple folder of the repo (these are both open source components, compiled from [this source](https://github.com/gkaindl/Community-mdnsResponder) on Debian 8).  lidmdnssd.so must be in your shared library search path (the easiest way to do this is to copy it to /usr/lib) or the C# DLL bindings will fail.  After that, you must launch `start-stop-daemon --start --exec <path/to/mdnsd>` (or equivalent) as root so that the library has access to the network resources it needs.  

The above is unneeded if you do not need discovery (i.e. if your device/machine's IP is known and does not change).  

###Discovery

If you do not need discovery you can skip this section too.  There are two classes for use in advertising and discovering Listeners:  `CouchbaseLiteServiceBroadcaster` and `CouchbaseLiteServiceBrowser`.  To advertise a service, the former is used as in the following example

```c#
CouchbaseLiteServiceBroadcaster broadcaster = new CouchbaseLiteServiceBroadcaster(null, 59840);
broadcaster.Name = "MyAwesomeService";
broadcaster.Start();
```

The `null` here indicates that the default IServiceBrowser should be use to perform the actual work (i.e. Bonjour).  The second argument is the port that your listener is operating on (this will be send out in the advertisement).  

To browse for services, use `CouchbaseLiteServiceBrowser` as follows:

```c#
CouchbaseLiteServiceBrowser browser = new CouchbaseLiteServiceBrowser(null);
browser.ServiceResolved += (sender, e) => {
    Log.D(TAG, "Discovered service: {0}", e.Service.Name);
};

browser.ServiceRemoved += (sender, e) => {
    Log.D(TAG, "Service destroyed: {0}", e.Service.Name);
};
browser.Start();
```

As above, the `null` indicates that the default register service (Bonjour) will be used.  The callbacks will be fired when the browser detects a service being registered or unregistered.  The `e` in this example contains the information needed to connect to the remote listener.  In particular `e.Service.HostEntry` contains the IPAddress information and `e.Service.Port` contains the port to connect on.

###Connection

Once you have the above information, you will be able to interact with the remote listener in a similar way to Sync Gateway.  On the listener side, the `CouchbaseLiteTcpListener` class is used:

```c#
CouchbaseLiteTcpListener listener = new CouchbaseLiteTcpListener(Manager.SharedInstance, 59840);
listener.Start();
```

See this in action [here](https://github.com/couchbase/couchbase-lite-net/blob/95dcffa511814e2b7499b019da8a1b9069fa8124/src/ListenerComponent/ListenerConsole/Program.cs)

This sets up the port for listening and handling incoming HTTP requests.  Valid API endpoints are identical to [Sync Gateway](http://developer.couchbase.com/mobile/develop/references/couchbase-lite/rest-api/index.html).  

###Extensibility

This component is designed with extensibility in mind.  These are the key classes and interfaces to use to support a different discovery or connection mechanism:

- **Connection**

    - `CouchbaseLiteServiceListener` - This base class has a few convenience functions, as well as containing the `CouchbaseLiteRouter` instance that will process incoming requests.  Your subclass must handle incoming connections, and pass the method verbs and endpoints to the router.

    - `CouchbaseListenerContext` - This base class implements most of the logic for parsing url query parameters, etc, out of the request URL.  Your subclass is responsible for supplying the URL, headers, and other information about the request that came in from the service listener.  This class is used by `CouchbaseLiteRouter`.

    - `ICouchbaseResponseWriter` - Your implementation is responsible for providing information about and performing writes to outgoing connections.  

- **Discovery**

    - `IServiceBrowser` - Your implementation is responsible for querying for and tracking the connectivity status of advertised services

    - `IRegisterService` - Your implementation is responsible for broadcasting the availability of a service in a way that is discoverable by IRegisterService