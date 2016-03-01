**NOTE** This page is deprecated, and is irrelevant for all releases starting with 1.3 (and any unofficial builds after 1.2).

Setting up SSL for use in .NET is not an easy task, especially among as many platforms as Couchbase Lite supports.  Here is a rundown of how to generate and use SSL keys / certificates for use with Couchbase Lite.

#Key and Certificate Generation

This section will show how to create a self-signed certificate for use with development.  If you already have a certificate and private key in `pvk` format then you don't need to do this.

##Windows

1) Launch a Visual Studio Command prompt **as Administrator**.  

2) Create a fake Certificate Authority (CA): `makecert -n "CN=<NameOfYourCA>" -r -sv <Filename>.pvk <Filename>.cer -len 2048 -a sha256`

3) Create an SSL certificate signed by the CA: `makecert -sr LocalMachine -ss MY -a sha256 -n="CN=<ipaddress_or_domain_name>" -sky exchange -pe -eku 1.3.6.1.5.5.7.3.1 -iv <PreviousFilename>.pvk <PreviousFilename>.cer`

## *Nix

TODO

# Key and Certificate Usage

## Windows

1) Ensure that you SSL certificate is installed.  Open up the MMC GUI as described in [this article](https://msdn.microsoft.com/en-us/library/ms788967(v=vs.110).aspx).  Your CA (Whether from a third party, or self-generated) should exist in the *Trusted Root Certification Authorities* section.  If it is not there, refer to the Installing a Certificate in the Trusted Root Certification Authorities Store section of [this page](https://msdn.microsoft.com/en-us/library/ms733813(v=vs.110).aspx).  Your SSL certificate should be in the *Personal* section.  While you are in this section, double click your certificate, switch to the details tab and copy down the *Thumbprint* value (removing any spaces).

2) Register the SSL certificate for use with your listener port.  First, you need to generate a GUID.  You can do this by running the `guidgen` command, selecting *Registry Format* and pressing the *Copy* button.  Make note of this somewhere.  Now run this command as Administrator:  `netsh http add sslcert ipport=0.0.0.0:<port> certhash=<Thumbprint> appid=<GUID>`.

3) Add an allowed listening path to the OS.  Run `netsh http add urlacl url=http://*:<port>/ user=<DOMAIN>\<username>`.  DOMAIN is optional, but username should be the name of the user who will be running the listener process.

## *Nix

TODO

## iOS 

TODO

## Android

TODO