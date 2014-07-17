# What Is It
The "usergroup" file can deal with useradd & groupadd automatically and portably.

# How It Works
Two instruction can be used: user and group.

The grammar of group is:

`group groupname id`

like

`group lightdm 95`


Und, the grammar of user is: 

`user username id groupname home_directory "Comment and more comment" shell [ additional groups ]`

like

`user lightdm 95 lightdm /var/lib/lightdm "LightDM Daemon Owner" /bin/false video audio`

**Always put "group" line in front of "user" line. It hurts.**