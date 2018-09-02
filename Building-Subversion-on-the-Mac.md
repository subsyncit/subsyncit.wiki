You might want to test the LZW compression that boosts the performance of the server side of Subversion for larger binaries **before** Svn 1.9.10 is released.

You'll have to [install Homebrew](https://homebrew.sh) first.

## To build on the Mac, here goes:

```
svn co https://svn.apache.org/repos/asf/subversion/trunk subversion
# or ...
# git svn clone -r HEAD https://svn.apache.org/repos/asf/subversion/trunk subversion
# or ...
# git clone https://github.com/apache/subversion.git --depth 1

cd subversion
brew install libtool apr apr-util
```
There's a missing config.sub file in the build folder as indicated by `ls build/config.sub`. If so, do:

```
cp /usr/local/Cellar/libtool/2.4.6_1/share/libtool/build-aux/config.sub build/
```

Then some config work to before running make (overwrite the version numbers for apr and apr-util):

```
autogen.sh
autoconf
./configure --build=x86_64 --prefix=/usr/local --with-zlib --with-apr=/usr/local/Cellar/apr/1.6.3/ --with-apr-util=/usr/local/Cellar/apr-util/1.6.1_1/
```

After that, there may be a missing `libtool` wrapper script, so do a `ls libtool` first. If it is missing, create it like so:

```
printf '#!/bin/sh\n\n/usr/local/bin/glibtool "$@"' > libtool
chmod +x libtool
```

After that, `make` should work.

```
make
```

The resulting binaries are in `subversion/svn/`, `subversion/svnadmin/` etc.

