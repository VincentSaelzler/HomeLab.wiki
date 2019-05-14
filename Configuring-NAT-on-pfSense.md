## pfSense Firewall

`Screenshots from 2019-05-11`

Services / DHCP Server / LAN
[Image]

Firewall / Aliases / IP
[Image]

Firewall / Aliases / Port
[Image]

Firewall / NAT
[Image]

Firewall Rule should be auto-created.
[Image]

## Troubleshooting

First, test from LAN
## Ubuntu Firewall

This doesn't seem to be an issue. I never changed anything from the default configuration. Bitcoin is currently installed on Ubuntu 16.04 LTS.

Testing from LAN seems to work. First, tested a random port (that shouldn't be open), then tested the actual Bitcoin port.

```
root@pve1:~# netcat -zv bitcoin0.vnet 8384
bitcoin0.vnet [192.168.27.220] 8384 (?) : Connection refused

root@pve1:~# netcat -zv bitcoin0.vnet 8333
bitcoin0.vnet [192.168.27.220] 8333 (?) open
```



At first, I couldn't connect from the public internet. **Rebooting the pfSense router fixed the issue!**