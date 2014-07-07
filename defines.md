`$SRCDIR/autobuild/defines` is the only essential file to define building of the package.

Parts of this file goes to `DEBIAN/control`, so use the [Debian Policy Manual](https://www.debian.org/doc/debian-policy/ch-controlfields.html) for reference.
```Bash
ABTYPE= [ autobuild | cmake | scons | self | python | perl | unsupported #Reserved for errors ] #essential
PKGNAME=name
PKGVER=x.y.z
PKGSEC=section
PKGDES="Description"
PKGDEP="dep1 dep2" #Depend
# Not essential
PKGRECOM="recom1 recom2" #Recommend
PKGREP="rep1 rep2" #
PKGCONFL="confl1 confl2" #Conflict
PKGBRK="break1 break2" #Break
PKGPROV="provide1 provide2" #Provide
# Extra Flags and build options
AUTOTOOLS_AFTER="" # ./configure (prefix, ...) $AUTOTOOLS_AFTER
CMAKE_AFTER="" # cmake (...) $CMAKE_AFTER
MAKE_AFTER="" # make $ABMK $MAKE_AFTER
# Put some extra commands below
(DO AS YOU WANT BUT READ THE SOURCE FIRST)
```