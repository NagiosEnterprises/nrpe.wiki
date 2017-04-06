# NRPE Wiki

## Page Contents
1. [Current Version](#user-content-current-version)
2. [What makes 3.0 better than 2.15?](#user-content-what-makes-30-better-than-215)
3. [Where is it?](#user-content-where-is-it)
4. [What Platforms does it run on?](#user-content-what-platforms-does-it-run-on)
5. [How to install](#user-content-how-to-install)
6. [How to get help](#user-content-how-to-get-help)

<h2 id="vers">Current Version</h2>
The current version of NRPE is 3.0.1. It was released on September 8, 2016.

<h2 id="better">What makes 3.0 better than 2.15?</h2>

* Two security holes have been closed
* Improvements to signal handling so the program is more stable
* Fixes to several issues that could cause the program to crash, or not start up
* Fixes to "allowed_hosts" processing problems
* check_nrpe can now use an optional config file
* Can now handle packet sizes of up to 64KB
* Can specify a larger payload size when talking to NSClient++
* Increased the key size for Diffie-Hellman encryption
* Will now use public-key encryption by default if available
* Can now specify minimum SSL/TLS version
* Can now check and/or require client certificates
* "make install" commands expanded to be able to create users and groups
* Should now configure, compile, install and run on many more systems, including most Linux distributions, BSD, OS X, AIX, HP-UX and Solaris
* The "-t <seconds>:<status>" format used by most other plugins can now be used by check_nrpe also
* Lots of bug fixes

<h2 id="where">Where is it?</h2>
Um, you're on the NRPE github page, so you should be able to find it. Oh, alright -- You can download a [zip version](https://github.com/NagiosEnterprises/nrpe/archive/nrpe-3.0.1.zip) or a [tar.gz version](https://github.com/NagiosEnterprises/nrpe/releases/download/3.0.1/nrpe-3.0.1.tar.gz)

<h2 id="platform">What Platforms does it run on?</h2>
NRPE is written for Unix-like systems. It should configure, compile, install and run with little or no trouble on:
* Linux (Any distribution moderately recent)
* BSD - FreeBSD, OpenBSD, NetBSD
* OS/X
* Solaris 10 and 11, x86 and Spark
* HP-UX 11
* AIX 7

<h2 id="install">How to install</h2>
In most cases, simply do:
```
      ./configure
      make all
      make install-groups-users
      make install
      make install-config
      make install-init
```

The last one can also be `make install-inetd` to run it on-demand.

<h2 id="help">How to get help</h2>
The best place for help is in the [Nagios core support forum](https://support.nagios.com/forum/viewforum.php?f=7) or the [plugins forum](https://support.nagios.com/forum/viewforum.php?f=35)

There are also some Knowledge Base articles in the [NRPE category](https://support.nagios.com/kb/category.php?id=10). In particular, check out:
* [NRPE - How To Install NRPE v3 From Source](https://support.nagios.com/kb/admin/edit-article.php?aid=515)
* [NRPE - Upgrading To NRPE v3 From Source](https://support.nagios.com/kb/admin/edit-article.php?aid=520)
* [NRPE - v3 Enhanced Security](https://support.nagios.com/kb/admin/edit-article.php?aid=519)
* [NRPE - Packet Size Explained](https://support.nagios.com/kb/admin/edit-article.php?aid=518)
* [NRPE - v3 check_nrpe Config File](https://support.nagios.com/kb/admin/edit-article.php?aid=517)
* [NRPE - v3 Compatibility With Previous Versions](https://support.nagios.com/kb/admin/edit-article.php?aid=516)
