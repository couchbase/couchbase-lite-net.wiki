This is an attempt to show versions of things that .NET is supposed to support.  This page may fall out of date, and the authoritative answer from this will come from the Couchbase support and/or management team.  Couchbase Lite .NET will be a .NET Standard 2.0 library as of the Couchbase Lite .NET 2.0 GA release (and hopefully, its beta release of 2.0).  

| .NET Runtime     | Minimum Runtime Version | Minimum OS version |
| ---------------- | ----------------------- | ------------------ |
| .NET Core Win    | 2.0                     | 10 (any supported) |
| .NET Core Mac    | 2.0                     | 10.12              |
| .NET Core Linux  | 2.0                     | n/a*               |
| .NET Framework   | 4.6.1                   | 10 (any supported) |
| UWP              | 6.0.1                   | 10.0.16299.0       |
| Xamarin iOS      | 10.14                   | 9.0                |
| Xamarin Android  | 8.0                     | 4.1 (API 16)       |

* There are many different variants of Linux, and we don't have the resources to test all of them.  They are tested on Ubuntu 16.04, but have been shown to work on CentOS, and in theory work on any distro supported by .NET Core.