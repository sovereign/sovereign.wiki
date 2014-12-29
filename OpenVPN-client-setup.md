After you've enabled the `vpn` role, here is how you use it.

The Ansible script has generated three profiles on the server: phone, laptop and tablet. These instructions assume installation on a OS X laptop.

Download and install [Viscosity](https://www.sparklabs.com/viscosity/)

Copy the file `/etc/openvpn/laptop/DOMAIN.ovpn` from the server.

From the Viscosity menu bar helper, choose Preferences. Click the + sign and import from File. Browse to the .ovpn file you downloaded. The profile should be imported automatically. Then connect to laptop to start the VPN.