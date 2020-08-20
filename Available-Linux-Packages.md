This is a non-exhaustive list of Linux distributions where Legendary is available as a package for the native package manager. Note that these packages are unofficial unless otherwise stated.

#### Arch (AUR)
[![AUR version](https://img.shields.io/aur/version/legendary?style=flat-square)](https://aur.archlinux.org/packages/legendary/)

AUR page: https://aur.archlinux.org/packages/legendary/

Please note that for the command below to work, you will need to have the package [yay](https://aur.archlinux.org/packages/yay/) installed or a different [AUR helper](https://wiki.archlinux.org/index.php/AUR_helpers).

If yay is not installed first, run this step. Otherwise, skip this step.
```bash
git clone https://aur.archlinux.org/yay.git
cd yay/
makepkg -si
```
Run this to install Legendary:
```bash
yay -S legendary
```

#### Fedora
[![Fedora package](https://img.shields.io/fedora/v/legendary/f32?style=flat-square)](https://src.fedoraproject.org/rpms/legendary)

Available in official Fedora [repositories](https://src.fedoraproject.org/rpms/legendary).

Run this to install Legendary:
```
sudo dnf install legendary
```

#### openSUSE
Available in openSUSE [community repositories](https://software.opensuse.org/package/legendary).

#### Gentoo

Available in [::guru](https://wiki.gentoo.org/wiki/Project:GURU). You'll need to [add the repository](https://wiki.gentoo.org/wiki/Ebuild_repository) “guru”.

``` shell
emerge games-util/legendary
```