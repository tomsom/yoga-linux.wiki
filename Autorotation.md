Autorotation does not work out of the box in Gnome. It can be fixed with a Gnome extension.

## 1. Install dependencies

fedora:

`dnf install iio-sensor-proxy`

ubuntu:

`apt install iio-sensor-proxy`

arch:

`pacman -S iio-sensor-proxy`

## 2. Install [Screen Rotate by shyzuz](https://extensions.gnome.org/extension/5389/screen-rotate/)
### 2.1 via the Gnome browser extension 
- Install the browser extension from Mozilla/Google respectively
([Firefox](https://addons.mozilla.org/en-US/firefox/addon/gnome-shell-integration/)|[Chrome](https://chrome.google.com/webstore/detail/gnome-shell-integration/gphhapmejobijbbhgpjhcjognlahblep)).
- Go to https://extensions.gnome.org/extension/5389/screen-rotate/
- Click install

### 2.2 via Extension Manager
_only if flatpak installedl; else see https://flatpak.org/setup/_
- `flatpak install com.mattjakeman.ExtensionManager`
- Open Extension Manager & go to the 'Browse' tab
- Search for 'Screen Rotate' & click install
- Go to 'Installed' and toggle the respective slider to it's on state

### 2.3 via Git
Go to https://github.com/shyzus/gnome-shell-extension-screen-autorotate#from-git for instructions

