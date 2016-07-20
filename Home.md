Welcome to the ops-snappy-platform wiki!

# Implementation Choices

* Currently, all Snappy changes to OpenSwitch repositories other than 'ops-build' are done through patches.
  * Snappy patch files are named \<repo-name\>-snappy.patch and can be found in ops-build/yocto/openswitch.
  * The changes in the patch files will eventually be pushed upstream to OpenSwitch.
* OpenSwitch is natively built using OpenEmbedded/BitBake/Yocto/Poky.  It is felt that trying to duplicate all the build "meta-data" in snapcraft is not sustainable.
  * The OpenSwitch objects are built using the native OpenEmbedded/BitBake/Yocto/Poky environment.
  * A new target 'install' has been added to the ops-build make which will pluck all OpenSwitch-specific objects from the ops-build build area and place them into the install area of the 'openswitch' part.
  * The x_openswitch plugin must modify the interpreter field in all ELFs since its location is different in Ubuntu.

# Current Status

* The Appliance switchd/ASIC simulator starts up but has several configuration errors.  The problem is being investigated.
* vtysh is now running, but many commands still have errors.  Most notably, the 'copy running-config' command hangs forever.  Work on this is underway.
* vtysh must be started using sudo. The problem is being investigated.
* The management port is not moved into the correct namespace for OpenSwitch so is inaccessible.  Work on this is underway.
* Several OpenSwitch daemons have not yet been enabled in Snappy. Work on this is underway.
* The first target for completion will be the OpenSwitch Appliance.

# Issues

* Auto start of OpenSwitch is blocked by several Snapd environment hurdles.
  * The lack of ordering of daemon startup.
  * The lack of daemon startup dependency on manually connected interfaces.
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
1. **OPTIONAL** (_REQUIRED_ if skip-native-build set to true) - make configure \<platform-name\>
1. **OPTIONAL** (_REQUIRED_ if skip-native-build set to true) - make

    Depending on the power of your build machine, this step can take several hours to complete.  Be patient.
1. cd $SNAPWORK/ops-snappy-platform
1. In snapcraft.yaml, change the 'Source' attribute of the 'openswitch' part to point to /work/ops-build.

    **Note Well!!**  Due to a dependecy issue in ops-build, if you have any OpenSwitch repositories set up as external sources (i.e. added using 'make devenv_add'), the OpenSwitch native build will rebuild those repositories every time.  This means that the native build will go through a long rebuild every time snapcraft is run.

    To avoid this rebuild every time, set the option '_**skip-native-build: true**_' in the openswitch part in your snapcraft.yaml file.  But be careful since snapcraft will no longer run the native build with this option set to 'true'.  You'll have to manually run 'make' in ops-build when it is needed.
1. snapcraft

# Installing
* Use snap to install your OpenSwitch Snap; it still requires devmode.
  * sudo snap install --devmode openswitch-\<platform-name\>*.snap
* The snap uses interfaces that are **not** automatically connected.
  * sudo snap connect openswitch-appliance:network-control ubuntu-core:network-control
  * sudo snap connect openswitch-appliance:network-manager ubuntu-core:network-manager
  * sudo snap connect openswitch-appliance:network-observe ubuntu-core:network-observe
* Check your installation (currently available on appliance platform only)
  * snapcheck.sh

# Starting OpenSwitch
* sudo /snap/bin/openswitch-appliance.start-openswitch
  * NOTE: OpenSwitch is started manually for development only.  Eventually, it will autostart on boot/installation.

# Stopping OpenSwitch
* sudo /snap/bin/openswitch-appliance.stop-openswitch

# Starting the vtysh (OpenSwitch CLI shell)
* sudo /snap/bin/openswitch-appliance.vtysh
  * The user starting the vtysh must belong to the **ops_netop** or **ops_admin** group.

# Creating A Snappy Appliance VM

The OpenSwitch Appliance snap assumes that it will be installed on an [Oracle VM VirtualBox](https://www.virtualbox.org/) with the following properties.
* In the absence of an official release of Ubuntu-Core, use the latest [Ubuntu Desktop ISO](http://releases.ubuntu.com/xenial/ubuntu-16.04-desktop-amd64.iso) as the OS.
* Allocate at least 1GB memory and 16GB of storage.
* Adapter 1 should have an Adapter Type of **Paraviritualized Network**
* Enable Adapters 2 - 4
* Set Adapters 2 - 4 Adapter Attached to "Bridged Adapter" Name "PANGP Virtual Ethernet Adapter".
* Add an additional four network adapters using VBoxManage
  * VBoxManage modifyvm "\<VM name\>" --nic5 bridged
  * VBoxManage modifyvm "\<VM name\>" --nic6 bridged
  * VBoxManage modifyvm "\<VM name\>" --nic7 bridged
  * VBoxManage modifyvm "\<VM name\>" --nic8 bridged
  * VBoxManage modifyvm "\<VM name\>" --bridgeadapter5 "PANGP Virtual Ethernet Adapter"
  * VBoxManage modifyvm "\<VM name\>" --bridgeadapter6 "PANGP Virtual Ethernet Adapter"
  * VBoxManage modifyvm "\<VM name\>" --bridgeadapter7 "PANGP Virtual Ethernet Adapter"
  * VBoxManage modifyvm "\<VM name\>" --bridgeadapter8 "PANGP Virtual Ethernet Adapter"
* If your management port (Adapter 1) is NAT, optionally use the host as your DNS resolver.
  * VBoxManage modifyvm "\<VM name\>" --natdnshostresolver1 on
* After installing Xenial on the VM and booting...
  * Install the VBox Guest Additions.
  * Install required packages on the VM
    * sudo apt install ntp libpam-radius-auth
  * Install snappy hello-world to bootstrap the snap environment.
    * sudo snap install hello-world
  * Use the legacy network interface naming scheme.
    * sudo sed -i 's/GRUB_CMDLINE_LINUX.*/GRUB_CMDLINE_LINUX="net.ifnames=0 biosdevname=0"/g' /etc/default/grub
    * sudo update-grub
  * sudo reboot

