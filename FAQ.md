- Can I save my own classes into a Couchbase Lite database?
    - Not directly.  This functionality is planned for a future release.  For the time being, you will need to serialize your class into a `Dictionary<string, object>` first and save that.  

- Do you support Unity3D?
    - No.  There was a period where we tried to support it but unfortunately it consumed too many resources and needed to be scrapped.  It will be evaluated again once Unity3D supports .NET Standard 2.0 and Nuget.  

- What do you support?
    - Couchbase Lite is a .NET Standard 1.4 project so any platform that implements this standard may be deployed to with the caveat that some platform specific functionality needs to be implemented.  Couchbase provides this platform specific functionality for .NET Core 1.0+, .NET Framework 4.6.1+, Xamarin iOS, Xamarin Android, and Universal Windows Platform.  These platforms cover a wide range of operating systems and so the following operating systems will be supported (probably, this page has no authority in this matter):
        - Windows 10+, Windows Server 2012+
        - macOS 10.11+
        - CentOS 7.2+
        - Ubuntu 14.04+
        - iOS 9.0+
        - Android 4.1 (API16)+

    - The following operating systems have been confirmed to work, but their support policy is unclear:
        - Windows 7, Windows 8, Windows 8.1

- Why use dependency injection instead of multi targeting?
    - Using the former makes it much easier to bring support to new platforms should we, or interested third parties, be so inclined.  Instead of recompiling the entire API, only a few targeted classes need to be written and injected.  