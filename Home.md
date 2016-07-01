Welcome to the ops-snappy-platform wiki!

# Current Status

* OpenSwitch network namespaces are not being setup and used properly.
* After rebasing, ops-restd fails because it tries to write to a read-only filesystem.  This is being investigated.
* The Appliance switchd/ASIC simulator crashes on startup.  The problem is being investigated.
* The first target for completion will be the OpenSwitch Appliance.  

# Issues

* The opennsl does not yet support linux 4.4.0 kernel, so ASIC interactions are not ported yet.
* The Alphanetworks support has not been ported yet.

# Supported Platforms

* appliance - See [Appliance Overview](http://www.openswitch.net/documents/dev/use-virtual-appliance) for more information.
* all other platforms are work-in-progress.

# Building

1. Create a working dir for snapcraft $SNAPWORK.
1. cd $SNAPWORK
1. git clone http://github.com/ops-snappy/ops-snappy-platform.git
1. Create a symbolic link between snapcraft.yaml and snapcraft-\<platform-name\>.yaml for the desired platform.
1. Create a working directory for the ops-build as close to root dir as possible - i.e /work

    This is because there is a bug in the nodejs build that will cause the build to fail if the path names are too long.
1. cd /work
1. git clone http://github.com/ops-snappy/ops-build.git
1. cd /work/ops-build
1. git checkout rel/dill
1. make configure \<platform-name\>
1. make

    Depending on the power of your build machine, this step can take several hours to complete.  Be patient.
1. cd $SNAPWORK/ops-snappy-platform
1. In snapcraft.yaml, change the 'Source' attribute of the 'openswitch' part to point to /work/ops-build.
1. snapcraft
