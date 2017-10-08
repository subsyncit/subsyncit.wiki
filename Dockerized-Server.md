Here's a [Docker version of Subversion and Apache2 with the right config](https://github.com/paul-hammant/alpine-svn-dav)

This has the right settings for Apache2 and subversion but no individual users by default. It is also basic port-80 Apache rather than with SSL (port 443). Maybe it's worth having a Lets-Encrypt setup too (TODO).

# Authentication type changes

> TODO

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

