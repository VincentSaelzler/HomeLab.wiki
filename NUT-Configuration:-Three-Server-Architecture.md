# UPS Poweroff on FreeNAS

### References

http://rogerprice.org/NUT/ConfigExamples.A5.pdf

Looks like it's coming in 11.3
https://github.com/freenas/freenas/pull/1753/commits/992f66c2d07af2d690a9b146be673fa30feed1b3
HOSTSYNC exposed in Upsmon.conf

This commit exposes the variable 'HOSTSYNC' in upsmon.conf file. It makes sure that the option is exposed in legacy UI as well and is configurable in ups service configuration.
Ticket: #43932
# Shutdown Story
1. Power is lost
2. `old-smart-1500` UPS goes `[OB]`
3. Countdown timers begin
    * pve1 begins countdown timer (5 min)
    * freenas begins countdown timer (10 min)
    * pve0 begins countdown timer (15 min)
4. pve1 shuts down
5. freenas shuts down
6. pve0 shuts down
7. ~~`old-smart-1500` UPS shuts down~~



#### Notable Differences from Master

Overall, there are less configuration files. In terms of the contents:

- nut.conf:
  - `netclient` vs `netserver`
- upsmon.conf
  - `MONITOR` directive
  - no `POWERDOWNFLAG`
- upssched.conf
  - the number of seconds for turn-off timer
- /bin/upssched-cmd
  - exactly the same