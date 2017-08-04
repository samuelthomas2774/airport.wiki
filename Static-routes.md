As we can now [create a script that will run when your AirPort base station starts up](Startup-scripts), we can do something useful -  for example, setting static routes. That is, routing an IP address, or a block of IP addresses, to another destination. You may want to do this, for example, if you have setup a VPN server on your local network.

You can setup routes using the `route` command. As the `man` command isn't available on AirPort firmware, you'll need to [go here instead](http://netbsd.gw.com/cgi-bin/man-cgi?route++NetBSD-current) to find how to use the `route` command.

For example, to route everything in `2001:db8:0:1::/64` to a gateway at `2001:db8:0:1::`, you'd use a command like this:

```sh
route add -inet6 2001:db8:0:1::/64 2001:db8:0:1::
```

Execute that (with your own IP addresses) on your AirPort base station, and everything going to an IP address in `2001:db8:0:1::/64` will go to `2001:db8:0:1::`. But only until you shut down (or restart) your AirPort base station. To make it persist, it needs to be run every time the device starts up.

To do that, instead of running it manually over SSH, you can add it to `/AirPort-startup.sh` on the USB drive connected to your AirPort base station and it will be run every time the device starts up (and the USB drive is connected). [You will have to have setup your device to do this first though.](Startup-scripts)

```sh
echo "route add -inet6 2001:db8:0:1::/64 2001:db8:0:1::" >> /Volumes/dk0/AirPort-startup.sh
```

If there's nothing already in `/AirPort-startup.sh`, that will create it and setup the route. If it already exists, check if there's a new line at the end first (and that nothing stops the script before). As said in [Startup scripts](Startup-scripts), you may prefer to have that script run another script in a directory you can access over SMB/AFP. In that case, add that line to whichever file `/AirPort-startup.sh` runs.

Just adding the command to `/AirPort-startup.sh` won't make the route active immediately. Run it yourself first, then `/AirPort-startup.sh` will automatically add it when your AirPort base station restarts.
