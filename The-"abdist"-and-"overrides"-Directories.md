# What Are They?
## The "abdist" Directory
The "abdist" directory, place at the root of source tree, acts as the temporary installation directory for built source or other files. And "abdist" will be packaged, and available for installation later on.

Note: Just imagine that "abdist/" acts as "/" while packaging.

## The "overrides" Directory
Placed as "autobuild/overrides", will be processed by autobuild as:

```Bash
cp -ar autobuild/overrides/. abdist/
```

... Right before "abdist" is packaged.

# Usage
## The "abdist" Directory
Don't touch it.

If things goes wrong, try rm -r'ing abdist.
## The "overrides" Directory
Simply put files in, with full paths. For example, if you want to put an extra configuration file "foo.conf" into "/etc/conf.d/" in your final package (so it will be installed to "/etc/conf.d" as "/etc/conf.d/foo.conf" when the package is installed), "foo.conf" should be put into 

```
"autobuild/overrides/etc/conf.d"
```

As...

```
"autobuild/overrides/etc/conf.d/foo.conf"
```

(Come on, you know how to make directories, don't you...)

# Next?
Proceed to [The QA Libraries](https://github.com/AOSC-Dev/autobuild3/wiki/The-QA-Libraries).