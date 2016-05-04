Welcome to the ops-snappy-platform wiki!

# Issues

* The Alphanetworks support has not been ported yet.

# Supported Platforms

* Alphanetworks SNX-60A0-486F (platform-name = alphanetworks-snx-60a0-486f)

# Building

1. Create a working dir for snapcraft $SNAPWORK.
1. cd $SNAPWORK
1. git clone http://github.com/ops-snappy/ops-snappy-platform.git
1. Edit ops-snappy-platform/snapcraft.yaml

    Change the name: to openswitch-\<platform name\>

    Change summary: to reflect the \<platform-name\>.

    Change description: to reflect the \<platform-name\>.

    Change parts: platform: to \<platform-name\>
1. Create a working directory for the ops-build as close to root dir as possible - /work

    This is because there is a bug in the nodejs build that will cause the build to fail if the path names are too long.
1. cd /work
1. git clone http://github.com/ops-snappy/ops-build
1. cd /work/ops-build
1. git checkout rel/dill
1. make configure \<platform-name\>
1. make

    Depending on the power of your build machine, this step can take several hours to complete.  Be patient.
1. cd $SNAPWORK/ops-snappy-platform
1. snapcraft
