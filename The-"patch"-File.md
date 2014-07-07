# Of Course Autobuild Supports Patching

## Files Involved
* autobuild/patches/*.{patch,diff}
* autobuild/patch

## How It Works
* If autobuild/patch doesn't exist, autobuild finds all *.patch or *.diff files in autobuild/patches/ and defaults "patch -Np1 -i $patches". MIND THE STRIP LEVEL! If "1" doesn't apply, write the "autobuild/patch" file.
* If autobuild/patch exists, it acts as a script file without Shebang, or "#!". It's just like autobuild/patch. Here below is an example of its usage:

```Bash
# Patches that doesn't apply to strip level 1.
patch -Np0 -i autobuild/patches/fix-build.patch
patch -d src/build -Np1 -i ../../autobuild/patches/fix-build-2.patch

# Changes to source, not an actual case!
sed -i 's/groups$(EXEEXT) //' src/Makefile.in
find man -name Makefile.in -exec sed -i 's/groups\.1 / /' {} \;
sed 
```

## The "patch" File Only Runs Once
After the patch file is successfully executed, and finished, autobuild writes a ".patch" file to the source root so when autobuild finds this file next time, the "autobuild/patch" file won't be run again. You may remove this file to run "autobuild/patch" file again (only when you know what you are doing!).

# Next?
Proceed to [The "build" File](https://github.com/AOSC-Dev/autobuild3/wiki/The-%22build%22-File).