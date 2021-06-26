This is a non-exhaustive list of Linux distributions where Legendary is available as a package for the native package manager. Note that these packages are unofficial unless otherwise stated.

#### Arch (AUR)
[![AUR version](https://img.shields.io/aur/version/legendary?style=flat-square)](https://aur.archlinux.org/packages/legendary/)

AUR page: https://aur.archlinux.org/packages/legendary/

Either install the package through your favorite [AUR helper](https://wiki.archlinux.org/index.php/AUR_helpers) or follow these steps to accomplish the same manually:

```bash
git clone https://aur.archlinux.org/legendary.git
cd legendary/
makepkg --cleanbuild --syncdeps --install --clean --rmdeps
```

#### Debian/Ubuntu (DUR)
DUR page: https://dur.hunterwittenborn.com/packages/legendary/
```bash
git clone https://dur.hunterwittenborn.com/legendary.git
cd legendary/
makedeb -s
sudo apt install ./*.deb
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