# It Functions As Its Name
Yes, anything beyond the build goes into "autobuild/beyond".

# It's A Script Without Magic
An example... Tada.

```Bash
ln -sv foo abdist/usr/lib/bar # Actions like linking libraries for compatibilities.

mkdir -p abdist/usr/share/applications/
cp -v src/tada.desktop abdist/usr/share/applications/ # Actions like missing files for installation.
```

# Next?
I need dinner... back later.