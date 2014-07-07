# Currently...
Currently there's one automatic QA library for checking package sanity:

* QA_PKGSEC

# QA_PKGSEC
This module is for checking if PKGSEC (Package Section) is available in standard Debian Package Manager settings. If this check returns failure, autobuild will be aborted right away to prevent unclean packages.

# Other QA Rules For Now

* Package prefix should always be "/usr", not "/", or even "/usr/local". In some special cases (like proprietary software packages, for example, Google Chrome), should be prefix-ed into "/opt".
* Libraries should be installed into "/usr/lib", not "/lib", "/lib64", "/usr/lib64" or anything in "/usr/local". If "/opt" case applies, you may put anything into "/opt", including the "lib" directory.
* Libraries with ".so" extension should have mode 755 in order to make sure that autobuild takes care of dependencies correctly (but some extension libraries should not have 755).
* Manpages are not compressed.
* ...

# Next?
Proceed to [Package Management Scripts and Configuration](https://github.com/AOSC-Dev/autobuild3/wiki/Package-Management-Scripts-and-Configuration).