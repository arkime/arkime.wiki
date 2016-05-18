Here is the jenkins job we use to build locally.  Feedback welcome.  

* We have github tell us to build.  
* Currently it doesn't deal with branches, I would love to get the branch name into the rpm for non master builds
* Currently just have one global jenkins build number, someday probably should do per branch per major.minor maybe

```
# We build to /nids/moloch for historical reasons.  

# For every build we wipe out the install
rm -rf /nids/moloch

# we previously built all the libraries in placed in /home/jenkins/files
./configure --prefix=/nids/moloch --with-libpcap=/home/jenkins/files/libpcap \
--with-yara=/home/jenkins/files/yara --with-GeoIP=/home/jenkins/files/GeoIP \
--with-glib2=/home/jenkins/files/glib-2 --with-curl=/home/jenkins/files/curl \
--with-lua=/home/jenkins/files/lua

# Copy in our private plugins
# cp -f /home/jenkins/plugins/*.c capture/plugins/

make clean
make
(cd capture/plugins/lua ; make)

# You don't have to run the tests, but we do
(cd tests; ./tests.pl)

make install
cp -r capture/plugins/lua/samples /nids/moloch/lua

VERSION=`sed 's/.*"\(.*\)\".*$/\1/' /nids/moloch/viewer/version.js | tr "-" "_"`
fpm -s dir -t rpm -n moloch -v $VERSION --iteration $BUILD_NUMBER /nids/moloch
# publish the rpm here
```