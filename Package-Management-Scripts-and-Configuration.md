# What Are They?
Files and scripts for package managers, like post-installation script. Here, they will all be discussed.

# autobuild/postinst
The post-install script, it requires the following attributes:

* Has mode 755
* Has magic (in this case, "#!/bin/sh" at the first line)

Sample script:

```Bash
#!/bin/sh
mkdir /var/lib/foo # Runtime directory for "foo" to work properly

```

# autobuild/prerm
The pre-removal script, it requires the following attributes:

* Has mode 755
* Has magic (in this case, "#!/bin/sh" at the first line)

Sample script:

```Bash
#!/bin/sh
rm -rf /var/lib/foo # Remove runtime directory which is no longer needed

```

# autobuild/conffiles
The configuration file list. In DPKG managed system, when a package is updated, and it contains some configuration file that may override the one you have currently, it will ask if to keep them, remove them, overwrite them or keep both copies.

**Any packages with user editable configuration should have them listed in "autobuild/conffiles"**

# autobuild/triggers
The trigger scriptlet for packages with specific pattern to be managed, like desktop entries (".desktop" files). 

Example, from desktop-file-utils:

```Bash
interest /usr/share/applications
```

It updates desktop entry database everytime a file or directory is being installed into "/usr/share/applications". The "interest $DIRECTORY" structure of this configuration file never changes, autobuild will take it from there.

# autobuild/alternatives
Alternatives configuration. [I DO NOT KNOW HOW TO EXPLAIN IT, PLEASE HELP]

Example, from sddm:

```Bash
alternative /lib/systemd/system/display-manager.service /lib/systemd/alternative/sddm.service 50
```

Syntax: 

```Bash
alternative $file_to_be_provided $alternative_itself $priority # priority: 0-99
```

# Next?
Proceed to [Your First Package](https://github.com/AOSC-Dev/autobuild3/wiki/Package-Management-Scripts-and-Configuration).

**"Hmm... it's getting serious now."**