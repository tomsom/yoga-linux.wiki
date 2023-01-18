This fix will enable va-api codecs for gpu, this way video playback decoding in browsers/apps will be taken on by gpu and not cpu, thus bringing better thermals/batterylife.

_Note: Remember to enable RPM Fusion repos before proceeding!_

## In summary

`sudo su` and execute following steps:

### Swap mesa default drivers with mesa-freeworld:
```
dnf swap mesa-va-drivers mesa-va-drivers-freeworld
```

### Install vdpau drivers:

```
dnf install mesa-vdpau-drivers-freeworld
```

### Reboot and enjoy!

***

_Thanks to [@Okazakee](https://github.com/Okazakee/) for providing this article <3_