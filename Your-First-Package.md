# Practice Mode ~
So far, you've learned about the basics of using autobuild to build a package. Now it's time for real deals... We will build "libcap", a library to provide POSIX 1003.1e capabilities in this practice.

# Find A Good Place
You should have a static build / working library to do your packaging. Let's use "/usr/src/build" here, shall we?

```Bash
mkdir -p /usr/src/build || true
cd /usr/src/build
```

# Get The Source
Get the source, yes, get the source...

```Bash
wget https://www.kernel.org/pub/linux/libs/security/linux-privs/libcap2/libcap-2.24.tar.xz
```

You may use aria2c, axel or anything to replace wget - according to your preference.

# Get Into The Source

```Bash
tar xf libcap-2.24.tar.xz &&
cd libcap-2.24
```

# "autobuild" Directory
Make a directory called "autobuild" at the source root.

```Bash
mkdir autobuild || true
```

# "defines" File
Use any editor you prefer to create "autobuild/defines", the main configuration file for autobuild to use.

Content of "autobuild/defines" are shown below:

```Bash
PKGNAME=libcap # According to previous descriptions, "libcap-2.24.tar.xz" means $PKGNAME equals libcap.
PKGVER=2.24 # According to previous descriptions, "libcap-2.24.tar.xz" means $PKGVER equals 2.24.
            # If version 2.24 of libcap is already installed, and you need to rebuild it,
            # change $PKGVER to 2.24-1. If 2.24-1 of libcap is already installed, $PKGVER should be 2.24-2,
            # And it goes on and on...
PKGSEC=libs
PKGDEP="attr glibc" # This package depends on "attr" and "glibc", please make sure they are both installed
                    # before you run autobuild.
PKGDES="a library to provide POSIX 1003.1e capabilities in this practice"
       # Description of this package.
```

DO NOT COPY THE CODE ABOVE, try to understand it first, then put it in file.

# "patch" File
This package needs some fixes before building. Use any editor you prefer to create "autobuild/patch".

Content of "autobuild/patch":

```Bash
sed -i "/SBINDIR/s#sbin#bin#" Make.Rules
```

# "build" File
"libcap" doesn't use autotools, cmake... nothing fits. So we have to use "self", or "autobuild/build" script here.

Content of "autobuild/build":

```Bash
make $ABMK && # $ABMK to make sure "-j" parameter is added after "make", to speed up build when necessary,
              # "&&" here is to make sure that nothing proceeds before "make $ABMK" is finished correctly.
make install prefix=/usr lib=/lib DESTDIR=`pwd`/abdist RAISE_SETFCAP=no 
             # Install built program into "abdist", `pwd` gives absolute directory for linking to work.
             # Again, "abdist" is the temporary directory for packaging process.
             # Any parameter after "make install" may vary between different packages.
```

# "beyond" File
"libcap" needs an extra configuration file example for user to reference, we need to install it to "abdist", too.

Content of "autobuild/beyond":

```Bash
install -Dm644 pam_cap/capability.conf \
    abdist/usr/share/doc/libcap/capability.conf.example
    # Installs this sample configuration file to "abdist", in "/usr/share/doc/libcap" so it will be installed
    # into the desired position. Again, "abdist" ACTS AS A TEMPORARY ROOT OF INSTALLATION, so 
    # "abdist" = "/" after the package is built.
```

# Run "autobuild"
Simply execute...

```Bash
autobuild
```

As super user "root" or "sudo" to build the package automatically.

# Get Package
After "autobuild" finishes its job successfully, you will find "libcap.deb" and "libcap_2.24.tar.xz" in your source root, and if you enabled RPM in $ABAPM (will be described later), you may find your RPM package in "~/rpmbuild/RPM/x86_64/" as "libcap-2.24-0.x86_64.rpm". 

* "libcap.deb" is the DPKG package built by autobuild.
* "libcap_2.24.tar.xz" is the archive of the autobuild configuration, or "autobuild" directory.
* "libcap-2.24-0.x86_64.rpm" is the RPM build by autobuild.

**AOSC Maintainers should always include these three files when uploading them.***

# Congratulations!
You've got the basics of using Autobuild!

# What Now?
Extra pages are available, on advanced usage, troubleshooting and autobuild development.

* [Second Practice: WGet](https://github.com/AOSC-Dev/autobuild3/wiki/Second-Practice:-WGet), build it yourself!