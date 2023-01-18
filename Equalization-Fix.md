This fix will enhance audio quality from the speakers using an equalizing preset with EasyEffects.
Using the custom preset gets a really good audio experience.
Shoutout to this [repo](https://github.com/JackHack96/EasyEffects-Presets) for the profiles.

## In summary

`sudo su` and execute following steps:

### Preparation:

fedora:

`dnf install pulseeffects`

### Update dnf letting switch pulseeffects -> easyeffects:
```
dnf update pulseeffects
```

### Install "Advanced Auto Gain" profile:
```
bash -c "$(curl -fsSL https://raw.githubusercontent.com/JackHack96/PulseEffects-Presets/master/install.sh)"
```

### Open EasyEffects and load auto gain profile:

- Navigate in up-left corner and load the new profile.
- Navigate to preferences and enable the startup service (first toggle)

***

_Thanks to [@Okazakee](https://github.com/Okazakee/) for providing this article <3_