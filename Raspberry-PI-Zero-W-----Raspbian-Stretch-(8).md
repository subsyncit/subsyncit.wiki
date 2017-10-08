I bought a "CHUWI HiBox Smart Mini PC" with 4G of RAM, 64G or Storage, a Quad Core Intel x5-Z8350 64bit CPU for $130. It came with Android 5.1 and Windows 10. I ended up blasting both off for Linux, attached a 4TB Seagate hard drive, and used it as my main testbed for Subsyncit development. 

It runs Welcome to Ubuntu 17.04.

## Essential Installs

```
sudo apt-get install subversion libapache2-mod-svn libsvn-dev apache2
sudo a2enmod dav
sudo a2enmod dav_svn
```

## Hardening SSH Access

```
sudo sed -i 's|[#]*PasswordAuthentication no|PasswordAuthentication yes|g' /etc/ssh/sshd_config
sudo sed -i 's|UsePAM no|UsePAM yes|g' /etc/ssh/sshd_config
```

## Subversion setup

svnadmin create /media/paul/sg4t/svnParent/svnRepo1
sudo chown -R www-data:www-data /media/paul/sg4t/svnParent
sudo htpasswd -cm /etc/apache2/dav_svn.passwd admin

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
Here are some Perl Scripts to effect the above changes:

```
sudo perl -pi -e 's/^#<Location \/svn>/<Location \/svn>/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's@^#</Location>@</Location>@' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's/^  #DAV svn/  DAV svn/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's@^  #SVNPath /var/lib/svn@  SVNPath /var/lib/svn@' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's/^  #AuthType Basic/  AuthType Basic/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's/^  #AuthName "Subversion Repository"/  AuthName "Subversion Repository"/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's@^  #AuthUserFile /etc/apache2/dav_svn.passwd@  AuthUserFile /etc/apache2/dav_svn.passwd@' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's/^  #AuthType Basic/  AuthType Basic/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's/^    #Require valid-user/    Require valid-user/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's@^  #AuthzSVNAccessFile /etc/apache2/dav_svn.authz@  AuthzSVNAccessFile /etc/apache2/dav_svn.authz@' /etc/apache2/mods-enabled/dav_svn.conf
# Some inserts
sudo perl -pi -e 's/DAV svn/DAV svn\nDavDepthInfinity on\nSVNListParentPath on\nSVNAutoversioning on/' /etc/apache2/mods-enabled/dav_svn.conf
```
## Creating the first user:

```
sudo htpasswd -c /etc/apache2/dav_svn.passwd <username>
```

## A fairly generous permissions file for subversion 

(everyone can change everything)

```
sudo sh -c 'echo "* = rw" > /etc/apache2/dav_svn.authz'
```
