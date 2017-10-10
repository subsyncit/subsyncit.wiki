Details on their site - [Bitnami-Subversion](https://bitnami.com/stack/subversion)

![image](https://user-images.githubusercontent.com/82182/31319270-1094605a-ac2e-11e7-8171-9a8002189324.png)

# Apache2 settings

These are the settings you'll need ADD to change in Apache's .conf file to allow Subsyncit modes of operation:

Here is a Perl oneliner that will do that for the Bitnami-Subversion image you can deploy to Amazon, Google Cloud or others:

```
perl -pi -e 's/DAV svn/DAV svn\nDavDepthInfinity on\nSVNAutoversioning on/' /opt/bitnami/apache2/conf/httpd.conf
```

Then do:

```
sudo /opt/bitnami/ctlscript.sh restart apache
```

# Enforcing Permissions for read/write

Here are perl oneliners to change to a permissions only setup:

```
perl -pi -e 's/# anon-access = read/anon-access = none/' /opt/bitnami/apache2/conf/httpd.conf
perl -pi -e 's/# auth-access = read/auth-access = write/' /opt/bitnami/apache2/conf/httpd.conf
```

# Authentication type changes

These need to be added to the Subversion block inside httpd.conf (Bitnami location of httpd.conf shown):

Here is the perl oneliner to do that:

```
perl -pi -e 's/DAV svn/DAV svn\nAuthType Basic\nAuthName "Subversion repository"\nrequire valid-user\nAuthUserFile /opt/bitnami/repository/users/' /opt/bitnami/apache2/conf/httpd.conf
```

# Creating users

```
sudo /opt/bitnami/apache2/bin/htpasswd -c /opt/bitnami/repository/users <username>
```

You will be prompted to choose a password. Also change `-c` to `-m` for second and subsequent invocations, as the former overwrites the file.

# Bitnami image extra step

One more thing for a Bitnami instance in order to enable writes from the client side: You will
need to read [this definitive page](https://docs.bitnami.com/aws/apps/subversion/#enabling-commits-over-https)
and do the section [Enabling Commits Over HTTP(S)?](https://docs.bitnami.com/aws/apps/subversion/#enabling-commits-over-https):

```
sudo chown -R daemon:subversion /opt/bitnami/repository
```
# SSL

Rather than use Amazon's SSL tech which would be free, I chose LetsEncrypt.

There's instructions to work through via the [EFF's instructions pages](https://certbot.eff.org/all-instructions/)
