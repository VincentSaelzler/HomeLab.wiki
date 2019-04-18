# Architecture
There are three machines involved. They are all running network ups tools (NUT).
1. Proxmox Master. Connected to the UPS via USB Cable. Doesn't actually run any VMs.
2. Proxmox Slave. Configured using standard configuration files.
3. FreeNAS Slave. Configured using FreeNAS web GUI.

Ideally, FreeNAS would have been the master. I was able to get the [UPS connected to FreeNAS via USB](https://github.com/VincentSaelzler/HomeLab/wiki/Connecting-APC-Smart-UPS-1500-in-FreeNAS-11.2-via-USB). However, the configuration options in the Web GUI were lacking. The alternative was to over-write what the web GUI auto generates. That, however, seemed kludgey to me.

The Proxmox node actually running the VMs can't be the master either, because it needs to shut down first.

Therefore, a third machine was required. It's not too big of a deal, because down the road, Proxmox will be clustered. An additional node that stores the configuration details will be required anyways.

# Shutdown Story
It's a timed shutdown process. The UPS estimates around an hour of run time, so fifteen minutes should be well outside of the danger zone.
1. Wall power fails; UPS goes on battery.
1. Proxmox Slave shuts off after 5 minutes.
1. FreeNAS Slave shuts off after 10 minutes.
1. Proxmox Master shuts off after 15 minutes.