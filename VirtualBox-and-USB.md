What a mess. I'll admit that recent versions haven't been quite as bothersome as they were in the past, particularly in Ubuntu, but I still stumble across users on various sites scratching their heads over how to get a VM to recognize even the most basic USB devices.  I found out a while back that...

### Five conditions must exist for USB devices to show up in a Windows VM while running VirtualBox under Linux:
1. VirtualBox, the Extension pack and the Guest Additions versions must all match. 
* For VirtualBox: Help > About
* For the Extension Pack: File > Preferences > Extensions
* For the Guest Additions: version is only available in repository, AFAIK: apt show virtualbox-guest-additions-iso

  Note: This last one might be optional, but it can't hurt. Also, don't rely on repository maintainers to keep these aligned! Under 
        Arch / Manjaro, it was not uncommon for the Extension pack to be multiple versions ahead of the main VirtualBox metapackage.
2. USB Controller must be enabled in the VM configuration options: Settings > USB > Enable... preferrably at 2.0+
3. VBox Guest Additions must be installed on the guest VM. With the VM running, click Devices > Insert Guest Additions CD Image and run the VBoxWindowsAdditions executable.
4. The user running VirtualBox must be in the vboxusers group. Sometimes. Recently, this hasn't been an issue for some reason. Doesn't hurt anything though, so at the command line, run "groups" to see what groups you are a member of. If vboxusers isn't in the list, run "sudo gpasswd -a $USER vboxusers" to add yourself then REBOOT.
5. At least one filter must be set up under Settings > USB > USB Device Filters. Clicking the top icon on the right (USB plug with solid blue dot) will create a 'universal' filter for any device. When the VM is running, you should now see a list when you go to Devices > USB that allows you to select devices to connect.