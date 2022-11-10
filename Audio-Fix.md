# Audio Fix
While not perfect this fix will make the audio at least bearable.
It will switch the audio output from the upper tweeters to the down firing woofers.
The fix is explained here: https://github.com/PJungkamp/yoga9-linux/issues/8#issuecomment-1265454056

## In summary

`sudo su` and execute following steps:

### Make sure to have i2c-tools and tlp installed:

fedora:

`dnf install i2c-tools tlp`

ubuntu:

`apt install i2c-tools tlp`

arch:

`pacman -S i2c-tools tlp`

### Create a service to switch to the woofers:

fedora specific:
```
cat > /etc/systemd/system/yoga7-bass-speaker-on.service << 'UNIT'
[Unit]
Description=yoga7 bass speaker on
After=tlp.service
[Service]
ExecStart=/bin/bash -c '/usr/sbin/i2cset -y 3 0x48 0x2 0 && /usr/sbin/i2cset -y 3 0x48 0x3 0'
[Install]
WantedBy=default.target
UNIT
```

### Disable sound power management:

_Note: This might come with a risk of damaging the speakers if over amplified_

```
cat > /etc/tlp.d/99_fix_yoga_speakers.conf << 'CONF'
SOUND_POWER_SAVE_ON_AC=0
SOUND_POWER_SAVE_ON_BAT=0
SOUND_POWER_SAVE_CONTROLLER=N
CONF
```

### Start and reload:
```
systemctl enable --now tlp.service
systemctl daemon-reload
systemctl enable --now yoga7-bass-speaker-on.service
```