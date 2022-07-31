AppArmor is the latest security watchdog now used in several linux distros, and for the most part, it works pretty well. After recently rebuilding my machine and installing Xubuntu though, I noticed that my streaming kept getting interrupted by the screen saver. Yes, I could have just disabled the screen saver altogether, but I'm old and set in my CRT-preserving ways. So I dove into the logs, and found that any time my browser (Brave, at the moment) tried to access the power management feature to disable sleep while I was streaming video, AppArmor was blocking the attempt. How am I supposed to re-watch SpaceBalls for 150th time if you keep blanking my screen?!

I *could* just **turn off AppArmor** entirely:
```sudo systemctl disable apparmor```

or **exempt Brave** completely:
```sudo ln -s /var/lib/snapd/apparmor/profiles/snap.brave.brave /etc/apparmor.d/disable/ && sudo systemctl reload apparmor```

but these all-or-nothing solutions always rub me the wrong way. Just like when I used to get "coached" that I was spending too much time on a problem and that I should just re-image. Feh.

The real solution is only a little complicated.  First, at least on my machine, AppArmor wasn't seeing the individual application policies that were installed by snap.  To fix that, you have to add the path to the snap policies to AppArmor's configuration.

_As always, be sure to make a backup of any file you go hacking at beforehand so that the stray semicolon doesn't crash your machine. Yes, I've done exactly that. Yes, more than once. Yes, I'm mildly offended that you're laughing, smartypants._

Edit ```/lib/apparmor/rc.apparmor.functions``` and add the path to the previously blank ADDITIONAL_PROFILE_DIR, around line 49:
```ADDITIONAL_PROFILE_DIR=/var/lib/snapd/apparmor/profiles/```

Next, edit snap's policy for Brave at ```/var/lib/snapd/apparmor/profiles/snap.brave.brave``` and add this block around line 2415:
```
dbus (send)
    bus=session
    interface=org.freedesktop.PowerManagement.Inhibit
    path=/org/freedesktop/PowerManagement/Inhibit
    member=Inhibit
    peer=(label=unconfined),
```
Once those changes are made, either reboot or use the ```sudo systemctl reload apparmor``` to force it to re-read its config.

Now, this solution can be applied to other applications or errors found in syslog (or messages, depending on your distro). For me, syslog was throwing errors like this:

Jul 24 07:08:41 ... **dbus**-daemon[2103]: message repeated 7 times: [ apparmor="DENIED" operation="dbus_method_call"  **bus="session"** **path="/org/freedesktop/PowerManagement/Inhibit"** **interface="org.freedesktop.PowerManagement.Inhibit"** **member="Inhibit"** **mask="send"** name="org.freedesktop.PowerManagement" pid=195615 label="snap.brave.brave" peer_pid=2391 peer_**label="unconfined"**]

If you look closely, all the info I used to generate my fix block is right there in the error, just begging you to cut and paste. All it takes is locating the policy for the application causing problems and carefully tweaking the profile. Whatever you copy and paste, just make sure it looks like its neighbor in the policy file -- including the presence/absence of quotes, whether spaces are escaped with '\\' etc.