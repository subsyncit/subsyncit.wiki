I bought a "CHUWI HiBox Smart Mini PC" with 4G of RAM, 64G or Storage, a Quad Core Intel x5-Z8350 64bit CPU for $130. It came with Android 5.1 and Windows 10. I ended up blasting both off for Linux, attached a 4TB Seagate hard drive, and used it as my main testbed for Subsyncit development. 

It runs Welcome to Ubuntu 17.04.


Pertinent section of `/etc/apache2/mods-enabled/dav_svn.conf`:
```
<Location /svn>

  # Uncomment this to enable the repository
  DAV svn

  SVNAutoversioning               On
  DavDepthInfinity on
  SVNListParentPath on
  #SVNCompressionLevel 0

  SVNParentPath /path/to/my/svnParentDir

  AuthType Basic
  AuthName "Subversion Repository"
  AuthUserFile /etc/apache2/dav_svn.passwd

  AuthzSVNAccessFile /etc/apache2/dav_svn.authz

  Require valid-user

</Location>
```



