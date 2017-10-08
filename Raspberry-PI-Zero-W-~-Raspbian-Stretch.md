A Raspberry Pi 0 W is $10 and could be the cheapest hardware platform for a Subversion install that suits Subsyncit.
For $80 there is a 200GB micro SD card to put in that. Rasbian Stretch is based on Debian 8, can use all of that space for decent Subversion server.

![Pi 0 W](https://user-images.githubusercontent.com/82182/31319218-6e12a404-ac2d-11e7-8cdd-a73f1668068d.jpeg)

Get 'NOOBS' from [the downloads folder on the raspberrypi.org site](https://www.raspberrypi.org/downloads/raspbian/). If you have an SD Card bigger than 32GB, make sure it is formatted as `FAT` and not `exFAT`. Don't worry after first boot (and you choosing Rasbian Stretch Lite), it will be reformatted as a Linux file system and use **all** of the storage of the SD card.

SSH for Rasbian is not enabled by default, so you'll need to do all of that connected to a screen. Despite improvements to the 'first installation' workflow for Raspberry PIs it is not always smooth, and having a keyboard, mouse, USB hub and display can simply be easiest.

This setup might be OK for a home/family situation. Most likely the running Subsyncit daemon(s) can't connect to a home deployed device while on the road, as you most likely would not have exposed it to the internet. But reconnection only when at home and only over WIFI is a choice that could be acceptable to many.

## Essential Installs

```
sudo apt-get install subversion libapache2-mod-svn libsvn-dev apache2
sudo a2enmod dav
sudo a2enmod authz_svn
sudo a2enmod dav_svn
```

## Hardening SSH Access

```
sudo sed -i 's|[#]*PasswordAuthentication no|PasswordAuthentication yes|g' /etc/ssh/sshd_config
sudo sed -i 's|UsePAM no|UsePAM yes|g' /etc/ssh/sshd_config
```

## Subversion setup

### Apache/DAV configuration

Pertinent section of `/etc/apache2/mods-enabled/dav_svn.conf`:

```
<Location /svn>
  DAV svn
  SVNAutoversioning On
  DavDepthInfinity on
  SVNListParentPath on
  SVNParentPath /var/lib/svn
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
sudo perl -pi -e 's@^  #SVNParentPath /var/lib/svn@  SVNParentPath /var/lib/svn@' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's/^  #AuthType Basic/  AuthType Basic/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's/^  #AuthName "Subversion Repository"/  AuthName "Subversion Repository"/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's@^  #AuthUserFile /etc/apache2/dav_svn.passwd@  AuthUserFile /etc/apache2/dav_svn.passwd@' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's/^  #AuthType Basic/  AuthType Basic/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's/^    #Require valid-user/    Require valid-user/' /etc/apache2/mods-enabled/dav_svn.conf
sudo perl -pi -e 's@^  #AuthzSVNAccessFile /etc/apache2/dav_svn.authz@  AuthzSVNAccessFile /etc/apache2/dav_svn.authz@' /etc/apache2/mods-enabled/dav_svn.conf
# Some inserts
sudo perl -pi -e 's/DAV svn/DAV svn\n  DavDepthInfinity on\n  SVNAutoversioning on/' /etc/apache2/mods-enabled/dav_svn.conf
```
### Creating the first user:

```
sudo htpasswd -c /etc/apache2/dav_svn.passwd <username>
```

### A fairly generous permissions file for Subversion 

(everyone can change everything)

```
sudo sh -c 'echo "* = rw" > /etc/apache2/dav_svn.authz'
```

### Creation of the actual repo

```
sudo mkdir -p /var/lib/svn
sudo svnadmin create /var/lib/svn/my_repo
sudo chown -R www-data:www-data /var/lib/svn/
```
# Linking Subsyncit to that

The URL will be `http://<The_PIs_IP_Address>/svn/myrepo`

Refer to [CLIENT-SETUP](/paul-hammant/subsyncit/blob/master/CLIENT-SETUP.md) for details on how to use that.