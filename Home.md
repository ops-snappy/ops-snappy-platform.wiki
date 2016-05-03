Welcome to the ops-snappy-platform wiki!

# Issues

* The Alphanetworks support has not been ported yet.

# Supported Platforms

* Alphanetworks SNX-60A0-486F (platform-name = alphanetworks-snx-60a0-486f)

# Building

1 Create a working dir for snapcraft $SNAPWORK.

2 cd $SNAPWORK

3 git clone http://github.com/ops-snappy/ops-snappy-platform.git

4 Edit ops-snappy-platform/snapcraft.yaml
    Change the name: to openswitch-<platform name>
    Change summary: to reflect the <platform-name>.
    Change description: to reflect the <platform-name>.
    Change parts: platform: to <platform-name>

5 Create a working directory for the ops-build as close to root dir as possible - /work
    This is because there is a bug in the nodejs build that will cause the build to fail if the path names are too long.

6 cd /work

7 git clone http://github.com/ops-snappy/ops-build

8 cd /work/ops-build

9 make configure <platform-name>

10 make

11 cd $SNAPWORK

12 snapcraft
