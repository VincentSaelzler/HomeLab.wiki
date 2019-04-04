# Steps Taken


```
Apr  3 19:24:33 freenas ugen0.5: <American Power Conversion Smart-UPS 1500 RM FW617.3.D USB FW8.1> at usbus0
```

```
Apr  3 19:24:37 freenas upsmon[6154]: UPS [ups]: connect failed: Connection failure: Connection refused
```

Initial attempt. Wasn't sure what to call the device.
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

Tryning a USB version of the `apcsmart` driver.
```
APC ups 1 Smart-UPS (apcsmart)
/dev/ugen0.5
=>

```


