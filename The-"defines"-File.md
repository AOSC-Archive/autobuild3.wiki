# What is this?
`$SRCDIR/autobuild/defines` is the only essential file to define building of the package.

Parts of this file goes to `DEBIAN/control`, so use the [Debian Policy Manual](https://www.debian.org/doc/debian-policy/ch-controlfields.html) for reference.

# Contents
```Bash
ABTYPE= [ autobuild | cmake | scons | self | python | perl] 
# In normal condition, ABTYPE is autodetected correctly.

PKGNAME=name # Usually we prefer the name of source tarball as package name
             # For example, kde-workspace-4.97.0.tar.xz, thus, PKGNAME would be kde-workspace

PKGVER=x.y.z{,{-,+}foo} # An example $PKGVER description. You should refer to the upstream for
                        # a canonical version, say, if tcllib has version 1.17, please do not
                        # write 1.17.0 at this time.

PKGSEC=section # For sections available read Debian Policy Manual or $srcroot/sets/section,
               # Only correct package section will pass the QA check!

PKGDES="Description" 
# At least descriptive (if you are REAL lazy, copy PKGNAME, but be prepared to be kicked).

PKGDEP="dep1 dep2" # Dependencies here, no worries if you left some behind, 
                   # the elfdep library will take care of them.

# All variables below are not essential.

PKGRECOM="recom1 recom2" # Recommend dependencies.
PKGREP="rep1 rep2" # Replaces what for installation?
PKGCONFL="confl1 confl2" # Conflict with...
PKGBRK="break1 break2" # Breaks with...
PKGPROV="provide1 provide2" # Provides...

# Extra Flags and build options
AUTOTOOLS_AFTER="" # ./configure (prefix, ...) $AUTOTOOLS_AFTER
CMAKE_AFTER="" # cmake (...) $CMAKE_AFTER
MAKE_AFTER="" # make $ABMK $MAKE_AFTER

# RPM specific parameters
RPMEXTRAPROVIDE="" # If they want hack, give them, let them eat it! (Whatever you say, RedHat)
ABRPMAUTOPROVONLY=[ yes | no ] # This sometimes brings trouble.
RPMEPOCH=? # Numbers only! $RPMEPOCH:$PKGVER

# Put some extra commands below
# For example...
ABMK=-j? # make $ABMK, to save some time...
# It's really recommended to export this in your shell rc.
MTER=Foo Bar <foobar@foo.bar> # overrides the default value fetched from
# /etc/maintainer

(DO AS YOU WANT BUT READ THE SOURCE FIRST)
```

# Next?
Proceed to [The "patch" File](https://github.com/AOSC-Dev/autobuild3/wiki/The-%22patch%22-File).