```
root@mail:/usr/local/src# wget https://github.com/maldua/zimbra-foss-builder/releases/download/zimbra-foss-build-ubuntu-22.04%2F10.1.0/zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104.tgz
--2024-08-27 02:59:27--  https://github.com/maldua/zimbra-foss-builder/releases/download/zimbra-foss-build-ubuntu-22.04%2F10.1.0/zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104.tgz
Resolving github.com (github.com)... 20.205.243.166
Connecting to github.com (github.com)|20.205.243.166|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://objects.githubusercontent.com/github-production-release-asset-2e65be/751477046/16a65b2e-3693-4037-886c-5fac7d111167?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=releaseassetproduction%2F20240827%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240827T025927Z&X-Amz-Expires=300&X-Amz-Signature=fdabe70ec2ba036b5750148d88652e225866b7344235e10ad0ff28d6c5d17c02&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=751477046&response-content-disposition=attachment%3B%20filename%3Dzcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104.tgz&response-content-type=application%2Foctet-stream [following]
--2024-08-27 02:59:27--  https://objects.githubusercontent.com/github-production-release-asset-2e65be/751477046/16a65b2e-3693-4037-886c-5fac7d111167?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=releaseassetproduction%2F20240827%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240827T025927Z&X-Amz-Expires=300&X-Amz-Signature=fdabe70ec2ba036b5750148d88652e225866b7344235e10ad0ff28d6c5d17c02&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=751477046&response-content-disposition=attachment%3B%20filename%3Dzcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104.tgz&response-content-type=application%2Foctet-stream
Resolving objects.githubusercontent.com (objects.githubusercontent.com)... 185.199.108.133, 185.199.110.133, 185.199.111.133, ...
Connecting to objects.githubusercontent.com (objects.githubusercontent.com)|185.199.108.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 224352266 (214M) [application/octet-stream]
Saving to: ‘zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104.tgz’

zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104. 100%[===========================================================================================================>] 213.96M  29.1MB/s    in 7.7s    

2024-08-27 02:59:36 (27.9 MB/s) - ‘zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104.tgz’ saved [224352266/224352266]

root@mail:/usr/local/src# tar zxvf zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104.tgz 
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/.BUILD_RELEASE_NO
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/README.txt
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/lib/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/lib/jars/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/util/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/util/modules/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/util/modules/packages.sh
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/util/modules/getconfig.sh
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/util/modules/postinstall.sh
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/util/utilfunc.sh
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/util/globals.sh
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/util/addUser.sh
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/Import_Wizard_Outlook.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/OSmultiserverinstall.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/Fedora Server Config.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/quick_start.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/MigrationWizard_Domino.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/admin.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/User Instructions for ZCS Import Wizard.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/Migration_Exch_Admin.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/RNZCSO_2005Beta.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/zimbra_user_guide.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/MigrationWizard.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/en_US/Zimbra iCalendar Migration Guide.pdf
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/docs/zcl.txt
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/readme_binary_en_US.txt
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/bin/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/bin/checkService.pl
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/bin/get_plat_tag.sh
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/bin/checkLicense.pl
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/bin/zmValidateLdap.pl
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/bin/zmdbintegrityreport
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/.BUILD_TYPE
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/.BUILD_PLATFORM
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/.BUILD_TIME_STAMP
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/.BUILD_RELEASE_CANDIDATE
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/install.sh
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/.BUILD_NUM
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/data/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/data/versions-init.sql
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-db_10.1.0.1718008419-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/Packages
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-admin-console-war_10.1.0.1721124229-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-conf-attrs_10.1.0.1717061267-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-conf_10.1.0.1715237394-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-timezone-data_4.0.0.1721128104-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-core-libs_10.1.0.1721128732-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-store-libs_10.1.0.1721128732-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-ldap_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-conf_10.1.0.1718008419-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-logger_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-store-libs_10.1.0.1721128732-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-webclient-war_10.1.0.1721128572-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-conf-msgs_10.1.0.1715237394-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-db_10.1.0.1718008419-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-conf-rights_10.1.0.1610613206-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-spell_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-service_10.1.0.1720592346-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-native-lib_10.1.0.1521095672-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-imapd_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-webclient-war_10.1.0.1721128572-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-dnscache_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-admin-console-war_10.1.0.1721124229-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-core-jar_10.1.0.1720592346-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mta_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-core_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-docs_10.1.0.1680161581-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-conf_10.1.0.1718008419-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-docs_10.1.0.1680161581-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-service_10.1.0.1720592346-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-conf-msgs_10.1.0.1715237394-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-war_10.1.0.1720592346-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-core-libs_10.1.0.1721128732-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-conf-rights_10.1.0.1610613206-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-snmp_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-war_10.1.0.1720592346-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-core-jar_10.1.0.1720592346-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-proxy_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-store_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-native-lib_10.1.0.1521095672-1.u22_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-common-mbox-conf-attrs_10.1.0.1717061267-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-apache_10.1.0.GA.4200000.UBUNTU22.64_amd64.deb
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-mbox-conf_10.1.0.1715237394-1.u22_amd64.changes
zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/packages/zimbra-timezone-data_4.0.0.1721128104-1.u22_amd64.deb
root@mail:/usr/local/src# cd zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104/
root@mail:/usr/local/src/zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104# ./install.sh 

Operations logged to /tmp/install.log.rTNe6hnS
Checking for existing installation...
    zimbra-license-tools...NOT FOUND
    zimbra-license-extension...NOT FOUND
    zimbra-network-store...NOT FOUND
    zimbra-ldap...NOT FOUND
    zimbra-logger...NOT FOUND
    zimbra-mta...NOT FOUND
    zimbra-dnscache...NOT FOUND
    zimbra-snmp...NOT FOUND
    zimbra-license-daemon...NOT FOUND
    zimbra-store...NOT FOUND
    zimbra-apache...NOT FOUND
    zimbra-spell...NOT FOUND
    zimbra-convertd...NOT FOUND
    zimbra-memcached...NOT FOUND
    zimbra-proxy...NOT FOUND
    zimbra-archiving...NOT FOUND
    zimbra-onlyoffice...NOT FOUND
    zimbra-core...NOT FOUND


----------------------------------------------------------------------
PLEASE READ THIS AGREEMENT CAREFULLY BEFORE USING THE SOFTWARE.
SYNACOR, INC. ("SYNACOR") WILL ONLY LICENSE THIS SOFTWARE TO YOU IF YOU
FIRST ACCEPT THE TERMS OF THIS AGREEMENT. BY DOWNLOADING OR INSTALLING
THE SOFTWARE, OR USING THE PRODUCT, YOU ARE CONSENTING TO BE BOUND BY
THIS AGREEMENT. IF YOU DO NOT AGREE TO ALL OF THE TERMS OF THIS
AGREEMENT, THEN DO NOT DOWNLOAD, INSTALL OR USE THE PRODUCT.

License Terms for this Zimbra Collaboration Suite Software:
https://www.zimbra.com/license/zimbra-public-eula-2-6.html
----------------------------------------------------------------------



Do you agree with the terms of the software license agreement? [N] Y



Use Zimbra's package repository [Y] 

Importing Zimbra GPG key

Configuring package repository

Checking for installable packages

Found zimbra-core (local)
Found zimbra-ldap (local)
Found zimbra-logger (local)
Found zimbra-mta (local)
Found zimbra-dnscache (local)
Found zimbra-snmp (local)
Found zimbra-store (local)
Found zimbra-apache (local)
Found zimbra-spell (local)
Found zimbra-memcached (repo)
Found zimbra-proxy (local)


Select the packages to install

Install zimbra-ldap [Y] y

Install zimbra-logger [Y] y

Install zimbra-mta [Y] y

Install zimbra-dnscache [Y] n

Install zimbra-snmp [Y] y

Install zimbra-store [Y] y

Install zimbra-apache [Y] y

Install zimbra-spell [Y] y

Install zimbra-memcached [Y] y

Install zimbra-proxy [Y] y
Checking required space for zimbra-core
Checking space for zimbra-store
Checking required packages for zimbra-store
zimbra-store package check complete.

Installing:
    zimbra-core
    zimbra-ldap
    zimbra-logger
    zimbra-mta
    zimbra-snmp
    zimbra-store
    zimbra-apache
    zimbra-spell
    zimbra-memcached
    zimbra-proxy

The system will be modified.  Continue? [N] y

Beginning Installation - see /tmp/install.log.rTNe6hnS for details...

                          zimbra-core-components will be downloaded and installed.
                            zimbra-timezone-data will be installed.
                   zimbra-common-mbox-conf-attrs will be installed.
                         zimbra-common-core-libs will be installed.
                           zimbra-common-mbox-db will be installed.
                          zimbra-common-core-jar will be installed.
                         zimbra-common-mbox-docs will be installed.
                         zimbra-common-mbox-conf will be installed.
                    zimbra-common-mbox-conf-msgs will be installed.
                  zimbra-common-mbox-conf-rights will be installed.
                   zimbra-common-mbox-native-lib will be installed.
                                     zimbra-core will be installed.
                          zimbra-ldap-components will be downloaded and installed.
                                     zimbra-ldap will be installed.
                                   zimbra-logger will be installed.
                           zimbra-mta-components will be downloaded and installed.
                                      zimbra-mta will be installed.
                          zimbra-snmp-components will be downloaded and installed.
                                     zimbra-snmp will be installed.
                         zimbra-store-components will be downloaded and installed.
                       zimbra-jetty-distribution will be downloaded and installed.
                                zimbra-mbox-conf will be installed.
                          zimbra-mbox-store-libs will be installed.
                       zimbra-mbox-webclient-war will be installed.
                                 zimbra-mbox-war will be installed.
                             zimbra-mbox-service will be installed.
                   zimbra-mbox-admin-console-war will be installed.
                                    zimbra-store will be installed.
                        zimbra-apache-components will be downloaded and installed.
                                   zimbra-apache will be installed.
                         zimbra-spell-components will be downloaded and installed.
                                    zimbra-spell will be installed.
                                zimbra-memcached will be downloaded and installed.
                         zimbra-proxy-components will be downloaded and installed.
                                    zimbra-proxy will be installed.

Downloading packages (10):
   zimbra-core-components
   zimbra-ldap-components
   zimbra-mta-components
   zimbra-snmp-components
   zimbra-store-components
   zimbra-jetty-distribution
   zimbra-apache-components
   zimbra-spell-components
   zimbra-memcached
   zimbra-proxy-components
      ...done

Removing /opt/zimbra
Removing zimbra crontab entry...done.
Cleaning up zimbra init scripts...done.
Cleaning up /etc/security/limits.conf...done.

Finished removing Zimbra Collaboration Server.


Installing repo packages (10):
   zimbra-core-components
   zimbra-ldap-components
   zimbra-mta-components
   zimbra-snmp-components
   zimbra-store-components
   zimbra-jetty-distribution
   zimbra-apache-components
   zimbra-spell-components
   zimbra-memcached
   zimbra-proxy-components
      ...done

Installing local packages (25):
   zimbra-timezone-data
   zimbra-common-mbox-conf-attrs
   zimbra-common-core-libs
   zimbra-common-mbox-db
   zimbra-common-core-jar
   zimbra-common-mbox-docs
   zimbra-common-mbox-conf
   zimbra-common-mbox-conf-msgs
   zimbra-common-mbox-conf-rights
   zimbra-common-mbox-native-lib
   zimbra-core
   zimbra-ldap
   zimbra-logger
   zimbra-mta
   zimbra-snmp
   zimbra-mbox-conf
   zimbra-mbox-store-libs
   zimbra-mbox-webclient-war
   zimbra-mbox-war
   zimbra-mbox-service
   zimbra-mbox-admin-console-war
   zimbra-store
   zimbra-apache
   zimbra-spell
   zimbra-proxy
      ...done

Running Post Installation Configuration:
Copying /tmp/install.log.rTNe6hnS to /opt/zimbra/log
Operations logged to /tmp/zmsetup.20240827-030704.log
Installing LDAP configuration database...done.
Setting defaults...

DNS ERROR resolving MX for mail.globaldataaksespersada.net.id
It is suggested that the domain name have an MX record configured in DNS
Change domain name? [Yes] y
Create domain: [mail.globaldataaksespersada.net.id] globaldataaksespersada.net.id
        MX: mail.globaldataaksespersada.net.id (103.170.97.38)

        Interface: 127.0.0.1
        Interface: ::1
        Interface: 103.170.97.38
done.
Checking for port conflicts

Main menu

   1) Common Configuration:                                                  
   2) zimbra-ldap:                             Enabled                       
   3) zimbra-logger:                           Enabled                       
   4) zimbra-mta:                              Enabled                       
   5) zimbra-snmp:                             Enabled                       
   6) zimbra-store:                            Enabled                       
        +Create Admin User:                    yes                           
        +Admin user to create:                 admin@globaldataaksespersada.net.id
******* +Admin Password                        UNSET                         
        +Anti-virus quarantine user:           virus-quarantine.fogcwkthz@globaldataaksespersada.net.id
        +Enable automated spam training:       yes                           
        +Spam training user:                   spam.asyrwttjob@globaldataaksespersada.net.id
        +Non-spam(Ham) training user:          ham.r3pqmuyfh@globaldataaksespersada.net.id
        +SMTP host:                            mail.globaldataaksespersada.net.id
        +Web server HTTP port:                 8080                          
        +Web server HTTPS port:                8443                          
        +Web server mode:                      https                         
        +IMAP server port:                     7143                          
        +IMAP server SSL port:                 7993                          
        +POP server port:                      7110                          
        +POP server SSL port:                  7995                          
        +Use spell check server:               yes                           
        +Spell server URL:                     http://mail.globaldataaksespersada.net.id:7780/aspell.php
        +Enable version update checks:         TRUE                          
        +Enable version update notifications:  TRUE                          
        +Version update notification email:    admin@globaldataaksespersada.net.id
        +Version update source email:          admin@globaldataaksespersada.net.id
        +Install mailstore (service webapp):   yes                           
        +Install UI (zimbra,zimbraAdmin webapps): yes                           

   7) zimbra-spell:                            Enabled                       
   8) zimbra-proxy:                            Enabled                       
   9) Default Class of Service Configuration:                                
   s) Save config to file                                                    
   x) Expand menu                                                            
   q) Quit                                    

Address unconfigured (**) items  (? - help) 6


Store configuration

   1) Status:                                  Enabled                       
   2) Create Admin User:                       yes                           
   3) Admin user to create:                    admin@globaldataaksespersada.net.id
** 4) Admin Password                           UNSET                         
   5) Anti-virus quarantine user:              virus-quarantine.fogcwkthz@globaldataaksespersada.net.id
   6) Enable automated spam training:          yes                           
   7) Spam training user:                      spam.asyrwttjob@globaldataaksespersada.net.id
   8) Non-spam(Ham) training user:             ham.r3pqmuyfh@globaldataaksespersada.net.id
   9) SMTP host:                               mail.globaldataaksespersada.net.id
  10) Web server HTTP port:                    8080                          
  11) Web server HTTPS port:                   8443                          
  12) Web server mode:                         https                         
  13) IMAP server port:                        7143                          
  14) IMAP server SSL port:                    7993                          
  15) POP server port:                         7110                          
  16) POP server SSL port:                     7995                          
  17) Use spell check server:                  yes                           
  18) Spell server URL:                        http://mail.globaldataaksespersada.net.id:7780/aspell.php
  19) Enable version update checks:            TRUE                          
  20) Enable version update notifications:     TRUE                          
  21) Version update notification email:       admin@globaldataaksespersada.net.id
  22) Version update source email:             admin@globaldataaksespersada.net.id
  23) Install mailstore (service webapp):      yes                           
  24) Install UI (zimbra,zimbraAdmin webapps): yes                           

Select, or 'r' for previous menu [r] 4

Password for admin@globaldataaksespersada.net.id (min 6 characters): [gUERfTj2s] Gdap085!

Store configuration

   1) Status:                                  Enabled                       
   2) Create Admin User:                       yes                           
   3) Admin user to create:                    admin@globaldataaksespersada.net.id
   4) Admin Password                           set                           
   5) Anti-virus quarantine user:              virus-quarantine.fogcwkthz@globaldataaksespersada.net.id
   6) Enable automated spam training:          yes                           
   7) Spam training user:                      spam.asyrwttjob@globaldataaksespersada.net.id
   8) Non-spam(Ham) training user:             ham.r3pqmuyfh@globaldataaksespersada.net.id
   9) SMTP host:                               mail.globaldataaksespersada.net.id
  10) Web server HTTP port:                    8080                          
  11) Web server HTTPS port:                   8443                          
  12) Web server mode:                         https                         
  13) IMAP server port:                        7143                          
  14) IMAP server SSL port:                    7993                          
  15) POP server port:                         7110                          
  16) POP server SSL port:                     7995                          
  17) Use spell check server:                  yes                           
  18) Spell server URL:                        http://mail.globaldataaksespersada.net.id:7780/aspell.php
  19) Enable version update checks:            TRUE                          
  20) Enable version update notifications:     TRUE                          
  21) Version update notification email:       admin@globaldataaksespersada.net.id
  22) Version update source email:             admin@globaldataaksespersada.net.id
  23) Install mailstore (service webapp):      yes                           
  24) Install UI (zimbra,zimbraAdmin webapps): yes                           

Select, or 'r' for previous menu [r] r

Main menu

   1) Common Configuration:                                                  
   2) zimbra-ldap:                             Enabled                       
   3) zimbra-logger:                           Enabled                       
   4) zimbra-mta:                              Enabled                       
   5) zimbra-snmp:                             Enabled                       
   6) zimbra-store:                            Enabled                       
   7) zimbra-spell:                            Enabled                       
   8) zimbra-proxy:                            Enabled                       
   9) Default Class of Service Configuration:                                
   s) Save config to file                                                    
   x) Expand menu                                                            
   q) Quit                                    

*** CONFIGURATION COMPLETE - press 'a' to apply
Select from menu, or press 'a' to apply config (? - help) a
Save configuration data to a file? [Yes] y
Save config in file: [/opt/zimbra/config.9862] 
Saving config in /opt/zimbra/config.9862...done.
The system will be modified - continue? [No] y
Operations logged to /tmp/zmsetup.20240827-030704.log
Setting local config values...done.
Initializing core config...Setting up CA...done.
Deploying CA to /opt/zimbra/conf/ca ...done.
Creating SSL zimbra-store certificate...done.
Creating new zimbra-ldap SSL certificate...done.
Creating new zimbra-mta SSL certificate...done.
Creating new zimbra-proxy SSL certificate...done.
Installing mailboxd SSL certificates...done.
Installing MTA SSL certificates...done.
Installing LDAP SSL certificate...done.
Installing Proxy SSL certificate...done.
Initializing ldap...done.
Setting replication password...done.
Setting Postfix password...done.
Setting amavis password...done.
Setting nginx password...done.
Setting BES searcher password...done.
Creating server entry for mail.globaldataaksespersada.net.id...done.
Setting Zimbra IP Mode...done.
Saving CA in ldap...done.
Saving SSL Certificate in ldap...done.
Setting spell check URL...done.
Setting service ports on mail.globaldataaksespersada.net.id...done.
Setting zimbraFeatureTasksEnabled=TRUE...done.
Setting zimbraFeatureBriefcasesEnabled=TRUE...done.
Checking current setting of zimbraReverseProxyAvailableLookupTargets
Querying LDAP for other mailstores
Searching LDAP for reverseProxyLookupTargets...done.
Adding mail.globaldataaksespersada.net.id to zimbraReverseProxyAvailableLookupTargets
Updating zimbraLDAPSchemaVersion to version '1717060748'
Setting TimeZone Preference...done.
Disabling strict server name enforcement on mail.globaldataaksespersada.net.id...done.
Initializing mta config...done.
Setting services on mail.globaldataaksespersada.net.id...done.
Adding mail.globaldataaksespersada.net.id to zimbraMailHostPool in default COS...done.
Creating domain globaldataaksespersada.net.id...done.
Setting default domain name...done.
Creating domain globaldataaksespersada.net.id...already exists.
Creating admin account admin@globaldataaksespersada.net.id...done.
Creating root alias...done.
Creating postmaster alias...done.
Creating user spam.asyrwttjob@globaldataaksespersada.net.id...done.
Creating user ham.r3pqmuyfh@globaldataaksespersada.net.id...done.
Creating user virus-quarantine.fogcwkthz@globaldataaksespersada.net.id...done.
Setting spam training and Anti-virus quarantine accounts...done.
Initializing store sql database...done.
Setting zimbraSmtpHostname for mail.globaldataaksespersada.net.id...done.
Configuring SNMP...done.
Setting up syslog.conf...done.
Setting zimbraLicenseNotificationEmail...done.
Setting zimbraReverseProxySSLProtocols...done.
Setting mailboxd_java_options...done.
Setting zimbra_zmjava_options...done.
Setting ldap_common_tlsciphersuite...done.
Setting ldap_common_tlsprotocolmin...done.
Setting amavis_sslversion...done.
Setting java options...done.
Checking ldap status....not running.
Starting ldap...done.
Starting servers...done.
Enabling jetty logging...done.
Installing common zimlets...
        com_zimbra_gotourl...done.
        com_zimbra_cert_manager...done.
        com_zimbra_bulkprovision...done.
        com_zimbra_proxy_config...done.
        com_zimbra_date...done.
        com_zimbra_adminversioncheck...done.
        com_zimbra_ymemoticons...done.
        com_zimbra_phone...done.
        com_zimbra_email...done.
        com_zimbra_webex...done.
        com_zimbra_viewmail...done.
        com_zimbra_mailarchive...done.
        com_zimbra_attachcontacts...done.
        com_zimbra_tooltip...done.
        com_zimbra_attachmail...done.
        com_zimbra_url...done.
        com_zimbra_srchhighlighter...done.
Finished installing common zimlets.
Restarting mailboxd...done.
Creating galsync account for default domain...done.

You have the option of notifying Zimbra of your installation.
This helps us to track the uptake of the Zimbra Collaboration Server.
The only information that will be transmitted is:
        The VERSION of zcs installed (10.1.0_GA_4200000_UBUNTU22_64)
        The ADMIN EMAIL ADDRESS created (admin@globaldataaksespersada.net.id)

Notify Zimbra of your installation? [Yes] n
Notification skipped
Setting up zimbra crontab...done.


Moving /tmp/zmsetup.20240827-030704.log to /opt/zimbra/log


Configuration complete - press return to exit 


root@mail:/usr/local/src/zcs-10.1.0_GA_4200000.UBUNTU22_64.20240727100104# 
```