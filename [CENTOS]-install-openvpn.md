```
[root@server src]# wget https://git.io/vpn -O openvpn-install.sh
[root@server src]# bash openvpn-install.sh
Welcome to this OpenVPN road warrior installer!

Which IPv4 address should be used?
     1) 202.43.255.77
     2) 10.15.0.9
     3) 10.130.249.210
IPv4 address [1]: 1

Which protocol should OpenVPN use?
   1) UDP (recommended)
   2) TCP
Protocol [1]:

What port should OpenVPN listen to?
Port [1194]:

Select a DNS server for the clients:
   1) Current system resolvers
   2) Google
   3) 1.1.1.1
   4) OpenDNS
   5) Quad9
   6) AdGuard
DNS server [1]:

Enter a name for the first client:
Name [client]: devops

OpenVPN installation is ready to begin.
Press any key to continue...
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
 * base: mirror.aktkn.sg
 * epel: repo.ugm.ac.id
 * extras: mirror.aktkn.sg
 * updates: mirror.aktkn.sg
Resolving Dependencies
--> Running transaction check
---> Package epel-release.noarch 0:7-11 will be updated
---> Package epel-release.noarch 0:7-14 will be an update
--> Finished Dependency Resolution

Dependencies Resolved

=============================================================================================================================================================================================================================================
 Package                                                        Arch                                                     Version                                                Repository                                              Size
=============================================================================================================================================================================================================================================
Updating:
 epel-release                                                   noarch                                                   7-14                                                   epel                                                    15 k

Transaction Summary
=============================================================================================================================================================================================================================================
Upgrade  1 Package

Total download size: 15 k
Downloading packages:
Delta RPMs disabled because /usr/bin/applydeltarpm not installed.
epel-release-7-14.noarch.rpm                                                                                                                                                                                          |  15 kB  00:00:00
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Updating   : epel-release-7-14.noarch                                                                                                                                                                                                  1/2
  Cleanup    : epel-release-7-11.noarch                                                                                                                                                                                                  2/2
  Verifying  : epel-release-7-14.noarch                                                                                                                                                                                                  1/2
  Verifying  : epel-release-7-11.noarch                                                                                                                                                                                                  2/2

Updated:
  epel-release.noarch 0:7-14

Complete!
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
 * base: mirror.aktkn.sg
 * epel: repo.ugm.ac.id
 * extras: mirror.aktkn.sg
 * updates: mirror.aktkn.sg
Package 1:openssl-1.0.2k-26.el7_9.x86_64 already installed and latest version
Package ca-certificates-2022.2.54-74.el7_9.noarch already installed and latest version
Package 2:tar-1.26-35.el7.x86_64 already installed and latest version
Resolving Dependencies
--> Running transaction check
---> Package openvpn.x86_64 0:2.4.12-1.el7 will be installed
--> Processing Dependency: libpkcs11-helper.so.1()(64bit) for package: openvpn-2.4.12-1.el7.x86_64
--> Running transaction check
---> Package pkcs11-helper.x86_64 0:1.11-3.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=============================================================================================================================================================================================================================================
 Package                                                      Arch                                                  Version                                                        Repository                                           Size
=============================================================================================================================================================================================================================================
Installing:
 openvpn                                                      x86_64                                                2.4.12-1.el7                                                   epel                                                529 k
Installing for dependencies:
 pkcs11-helper                                                x86_64                                                1.11-3.el7                                                     epel                                                 56 k

Transaction Summary
=============================================================================================================================================================================================================================================
Install  1 Package (+1 Dependent package)

Total download size: 585 k
Installed size: 1.4 M
Downloading packages:
(1/2): openvpn-2.4.12-1.el7.x86_64.rpm                                                                                                                                                                                | 529 kB  00:00:00
(2/2): pkcs11-helper-1.11-3.el7.x86_64.rpm                                                                                                                                                                            |  56 kB  00:00:00
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                                                                                        1.2 MB/s | 585 kB  00:00:00
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : pkcs11-helper-1.11-3.el7.x86_64                                                                                                                                                                                           1/2
pam_tally2: Error opening /var/log/tallylog for update: Permission denied
pam_tally2: Authentication error
useradd: failed to reset the tallylog entry of user "openvpn"
  Installing : openvpn-2.4.12-1.el7.x86_64                                                                                                                                                                                               2/2
  Verifying  : openvpn-2.4.12-1.el7.x86_64                                                                                                                                                                                               1/2
  Verifying  : pkcs11-helper-1.11-3.el7.x86_64                                                                                                                                                                                           2/2

Installed:
  openvpn.x86_64 0:2.4.12-1.el7

Dependency Installed:
  pkcs11-helper.x86_64 0:1.11-3.el7

Complete!

Notice
------
'init-pki' complete; you may now create a CA or requests.

Your newly created PKI dir is:
* /etc/openvpn/server/easy-rsa/pki

* Using Easy-RSA configuration: Not found

* IMPORTANT: Easy-RSA 'vars' template file has been created in your new PKI.
             Edit this 'vars' file to customise the settings for your PKI.
             To use a global vars file, use global option --vars=<YOUR_VARS>

* Using x509-types directory: /etc/openvpn/server/easy-rsa/x509-types


* Using Easy-RSA configuration:
  /etc/openvpn/server/easy-rsa/pki/vars

* Using SSL: openssl OpenSSL 1.0.2k-fips  26 Jan 2017

..............................+++
...............................+++

Notice
------
CA creation complete. Your new CA certificate is at:
* /etc/openvpn/server/easy-rsa/pki/ca.crt


* Using Easy-RSA configuration:
  /etc/openvpn/server/easy-rsa/pki/vars

* Using SSL: openssl OpenSSL 1.0.2k-fips  26 Jan 2017

Generating a 2048 bit RSA private key
...................................................+++
....+++
writing new private key to '/etc/openvpn/server/easy-rsa/pki/07d6d17e/temp.1.1'
-----

Notice
------
Keypair and certificate request completed. Your files are:
* req: /etc/openvpn/server/easy-rsa/pki/reqs/server.req
* key: /etc/openvpn/server/easy-rsa/pki/private/server.key

Using configuration from /etc/openvpn/server/easy-rsa/pki/07d6d17e/temp.4.1
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'server'
Certificate is to be certified until Sep 15 01:11:49 2033 GMT (3650 days)

Write out database with 1 new entries
Data Base Updated

Notice
------
Certificate created at:
* /etc/openvpn/server/easy-rsa/pki/issued/server.crt

Notice
------
Inline file created:
* /etc/openvpn/server/easy-rsa/pki/inline/server.inline


* Using Easy-RSA configuration:
  /etc/openvpn/server/easy-rsa/pki/vars

* Using SSL: openssl OpenSSL 1.0.2k-fips  26 Jan 2017

Generating a 2048 bit RSA private key
..+++
.................+++
writing new private key to '/etc/openvpn/server/easy-rsa/pki/f4761b0c/temp.1.1'
-----

Notice
------
Keypair and certificate request completed. Your files are:
* req: /etc/openvpn/server/easy-rsa/pki/reqs/devops.req
* key: /etc/openvpn/server/easy-rsa/pki/private/devops.key

Using configuration from /etc/openvpn/server/easy-rsa/pki/f4761b0c/temp.4.1
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'devops'
Certificate is to be certified until Sep 15 01:11:49 2033 GMT (3650 days)

Write out database with 1 new entries
Data Base Updated

Notice
------
Certificate created at:
* /etc/openvpn/server/easy-rsa/pki/issued/devops.crt

Notice
------
Inline file created:
* /etc/openvpn/server/easy-rsa/pki/inline/devops.inline


* Using Easy-RSA configuration:
  /etc/openvpn/server/easy-rsa/pki/vars

* Using SSL: openssl OpenSSL 1.0.2k-fips  26 Jan 2017

Using configuration from /etc/openvpn/server/easy-rsa/pki/3d9d8a85/temp.3.1

Notice
------
An updated CRL has been created:
* /etc/openvpn/server/easy-rsa/pki/crl.pem

Created symlink from /etc/systemd/system/multi-user.target.wants/openvpn-iptables.service to /etc/systemd/system/openvpn-iptables.service.
Created symlink from /etc/systemd/system/multi-user.target.wants/openvpn-server@server.service to /usr/lib/systemd/system/openvpn-server@.service.

Finished!

The client configuration is available in: /root/devops.ovpn
New clients can be added by running this script again.
[root@server src]#
```

***

**proceed**
```
/usr/sbin/openvpn --status /run/openvpn-server/status-server.log --status-version 2 --suppress-timestamps --config server.conf
```

```
systemctl enable openvpn-server@server.service
systemctl start openvpn-server@server.service
```

***
**add client config**
```
[root@server src]# bash openvpn-install.sh
OpenVPN is already installed.

Select an option:
   1) Add a new client
   2) Revoke an existing client
   3) Remove OpenVPN
   4) Exit
Option: 1

Provide a name for the client:
Name: client

* Using Easy-RSA configuration:
  /etc/openvpn/server/easy-rsa/pki/vars

* Using SSL: openssl OpenSSL 1.0.2k-fips  26 Jan 2017

Generating a 2048 bit RSA private key
...+++
.............+++
writing new private key to '/etc/openvpn/server/easy-rsa/pki/ce7c6890/temp.1.1'
-----

Notice
------
Keypair and certificate request completed. Your files are:
* req: /etc/openvpn/server/easy-rsa/pki/reqs/client.req
* key: /etc/openvpn/server/easy-rsa/pki/private/client.key

Using configuration from /etc/openvpn/server/easy-rsa/pki/ce7c6890/temp.4.1
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'client'
Certificate is to be certified until Sep 15 12:58:58 2033 GMT (3650 days)

Write out database with 1 new entries
Data Base Updated

Notice
------
Certificate created at:
* /etc/openvpn/server/easy-rsa/pki/issued/client.crt

Notice
------
Inline file created:
* /etc/openvpn/server/easy-rsa/pki/inline/client.inline


client added. Configuration available in: /root/client.ovpn
[root@server src]#
```

***

**centos client**
```
yum install openvpn easy-rsa
systemctl start openvpn@client-config
cp client.ovpn /etc/openvpn/client-config.conf
systemctl start openvpn@client-config
systemctl status openvpn@client-config
systemctl enable openvpn@client-config
```
***
**ubuntu client**
```
apt-get install openvpn
cp client.ovpn /etc/openvpn/client.conf
systemctl start openvpn@client
systemctl enable openvpn@client
systemctl status openvpn@client
```
***

**windows client**
```
https://openvpn.net/community-downloads/
```