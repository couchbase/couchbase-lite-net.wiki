#Listener on Windows

You cannot create a CouchbaseLiteServiceListener on Windows without first authorizing the URL as an admin.  Run this command as an Administrator:

`netsh http add urlacl url=http://*:<PORT_YOU_CHOOSE>/ user=<DOMAIN>\<username>`

In my case for running unit tests I was choosing port 59840 and my username is borrrden (no domain) so it became this:

`netsh http add urlacl url=http://*:59840/ user=borrrden`

Don't forget the slash at the end of the URL or you will get an incorrect parameter error.