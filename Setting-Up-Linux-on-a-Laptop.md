This is meant for debian/ubuntu based distros.

## Making sure it goes to sleep when closed

open /etc/systemd/logind.conf in your editor of choice, with sudo.

Find the line ```#HandleLidSwitchDocked=ignore```

Uncomment the line and change ignore to suspend. When youre done it should look like:
```HandleLidSwitchDocked=suspend```