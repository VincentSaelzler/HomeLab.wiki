# Steps Taken

Plug in USB, and look for device name in logs.
```
ugen0.5: <American Power Conversion Smart-UPS 1500 RM FW617.3.D USB FW8.1> at usbus0
```

Initial attempt. Wasn't sure what to call the device. These connection refused errors repeatedly show up in the logs. I believe the error rate matches the default polling frequency of 2 seconds.
```
APC ups 1 Smart-UPS (apcsmart)
ugen0.5
=>
Apr  3 19:29:31 freenas upsmon[7435]: UPS [old-smart-1500]: connect failed: Connection failure: Connection refused
```

Got a more specific suggestion on what to call the device, but still get same error.
```
APC ups 1 Smart-UPS (apcsmart)
/dev/ugen0.5
=>
Apr  3 19:29:31 freenas upsmon[7435]: UPS [old-smart-1500]: connect failed: Connection failure: Connection refused
```

Trying a USB version of the driver. The connection refused errors seem to have stopped; I'll take that as progress.
```
APC ups 2 Smart-UPS USB USB (usbhid-ups)
/dev/ugen0.5
=>
smartd[11056]: Configuration file /usr/local/etc/smartd.conf parsed but has no entries
```


