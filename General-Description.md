# So, what is Autobuild?

Autobuild (and in this case, autobuild3 means "autobuild for OS3") is the packaging and maintaining toolkit used by AOSC Core Team (good guys who builds AOSC OS, and AnthonOS + CentralPoint which derives from it). The basic concept of flow of autobuild3 is shown below:

1. Packager writes configuration files (described in various pages, just read from the first page to the last)
2. Packager launches autobuild
3. autobuild reads the configuration files, checks the environment and chooses the right way of building the software into packages
4. autobuild automatically (of course) builds the software
5. autobuild loads its QA library and checks if the package is good to be released officially
6. autobuild builds the packages (by default, autobuild builds a dpkg package, but you can make it build a RPM copy of package, too)

## The "real" flow:
```
autobuild/defines -> autobuild/patch -> autobuild/build (if exists) -> Build -> autobuild/beyond -> Voila
```

**"I have to tell you that it's a great tool."** --_Jeff Bai_

(I was just kidding above)

# Next?
Proceed to [The "defines" File](https://github.com/AOSC-Dev/autobuild3/wiki/The-%22defines%22-File).