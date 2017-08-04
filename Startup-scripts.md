AirPort firmware is rebuilt at boot, so any changes made to the system will be cleared when rebooting. The configuration is stored in another partition, mounted at `/mnt/Flash`. Anything in there stays there across reboots. On (at least) the AirPort Extreme (802.11ac, version 7.7.8) there are two symbolic links in the `/etc` directory:

```
airport-extreme# ls -la /etc
...
lrwxr-xr-x   1 root  wheel     19 Aug 30  2016 rc.local -> /mnt/Flash/rc.local
lrwxr-xr-x   1 root  wheel     28 Aug 30  2016 rc.shutdown.local -> /mnt/Flash/rc.shutdown.local
...

```

`/etc/rc.local` is run at boot, and is a symbolic link to `/mnt/Flash/rc.local`.  (`/etc/rc.shutdown.local` is run by the `shutdown` command - at system shutdown.) This means we can add a script there and is will run when the device boots - even with the rest of the system being wiped.
