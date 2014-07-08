# How Did You Do?
So maybe you've finished building "libcap" with the help of the instructions... Good, so let's have a practice, without any help or instructions...

# So Now?
Let's build WGet 1.15 from scratch, with the following information given:

* Source code can be downloaded from
```
http://mirrors.ustc.edu.cn/gnu/wget/wget-1.15.tar.xz
```
* It depends on **openssl, glibc, libidn, and util-linux**.
* It's a network utility to retrieve files from the Internet.
* We need to pass the following parameters to "./configure": **--enable-nls, --with-ssl=openssl**.

# How Did I Do?
You may check the configuration from the official developement repository:
```
http://repo.anthonos.org/os3-next/os3-packages/stage-6-ab/wget_1.15.tar.xz
```

Compare yours to ours, how did you do, eh?