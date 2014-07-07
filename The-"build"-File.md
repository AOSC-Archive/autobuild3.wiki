# What Is This?
The "build" file (autobuild/build) is for overriding the usual package building process, it runs when this file exists. You may use ABTYPE to override this, to skip execution of "autobuild/build".

# Example For "autobuild/build"
```Bash
# Sometimes there are source tree without any kind of configuration management like autotools.
# So here, we need to run "make" manually here.

make $ABMK # If you are not sure what $ABMK is, read "The 'defines' File" page in this wiki.
make install DESTDIR=`pwd`/abdist # Install. $DESTDIR is not defined by autobuild, it can be anything. 
                                  # `pwd` provides an absolute directory so the libraries and executatbles
                                  # links correctly.
```

Again, here above is just a script without its "Magic" / "#!" / "Shebang" .

# Next?
Proceed to [The "beyond" File](https://github.com/AOSC-Dev/autobuild3/wiki/The-%22beyond%22-File).