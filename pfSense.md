# Initial pfSense Setup

Should VLANS be set up?
```n```

Enter the WAN interface name:
```em0```

Enter the LAN interface name:
```em1```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/3afa3761-3841-474c-91e9-b6d6ca3431dc)

WAN IPV4: ```10.0.17.100/24```

WAN upstream gateway: ```10.0.17.2```

LAN IPV4: ```10.0.5.2/24```

IPV6? ```n```

DHCP? ```n```

Revert to HTTP as the webConfigurator protocol? ```n```

### To test:

Enter shell: ```8```

```
ping google.com
```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/76dc029d-605c-44a6-90de-c21e6c80b16c)
