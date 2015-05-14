Using the Listener Component you can turn nearly any machine or device capable of running Couchbase Lite into a replication endpoint for another Couchbase Lite instance (the exception being Android devices running on an API level below Jellybean).  There are two stages to this process:  discovery and connection.

###Usage Notes

By default, the listener uses Wireless Zeroconfig (Bonjour) to advertise and discover services.  This means that Windows must have Bonjour installed for this to work (if you have iTunes installed, then you already have it.  If not, you can install iTunes or [this](https://support.apple.com/kb/DL999?locale=en_US)).  On Linux, you must make use of the support files in the src/ListenerComponent/Couchbase.Lite.Listener.Shared/vendor/Apple folder of the repo (these are both open source components, compiled from [this source](http://opensource.apple.com/tarballs/mDNSResponder/mDNSResponder-567.tar.gz) on Debian 8).  libdns_sd.so must be in your shared library search path (the easiest way to do this is to copy it to /usr/lib) or the C# DLL bindings will fail.  After that, you must launch `start-stop-daemon --start --exec <path/to/mdnsd>` (or equivalent) as root so that the library has access to the network resources it needs.  

The above is unneeded if you do not need discovery (i.e. if your device/machine's IP is known and does not change).  

###Discovery

If you do not need discovery you can skip this section too.  There are two classes for use in advertising and discovering Listeners:  `CouchbaseLiteServiceBroadcaster` and `CouchbaseLiteServiceBrowser`.  To advertise a service ...(To be continued)