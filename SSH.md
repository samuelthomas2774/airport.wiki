You can enable SSH on AirPort devices by setting the `dbug` property to `0x3000`.

### With [AirPyrt](AirPyrt):

```sh
python -m acp -t {ipv4-address} -p {password} --setprop dbug 0x3000

```

{ipv4-address} should be the IPv4 address of the AirPort device.  
{password} should be the admin password of the AirPort device.

Remember you must restart the device to change any settings.

Example:

```sh
python -m acp -t 10.0.1.1 -p password --setprop dbug 0x3000
python -m acp -t 10.0.1.1 -p password --reboot

```