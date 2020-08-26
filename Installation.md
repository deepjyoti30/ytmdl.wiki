## Table of Contents

- **[Requirements](#requirements)**
- **[Installation](#installation)**
    - [PyPI](#pypi)
    - [Arch Linux](#arch-linux)
    - [Gentoo](#gentoo)
    - [Manual](#manual)

## Requirements

- Python 3.x
- ffmpeg

## Installation

### PyPI

**System Wide Install** (requires `sudo`)

```console
pip install ytmdl
```

**User Install** (no `sudo`)

```console
pip install --user ytmdl
```

### Arch Linux

`ytmdl` is available in AUR as `ytmdl`. It can be found [here](https://aur.archlinux.org/packages/ytmdl/)

>NOTE: The git version is availble as `ytmdl-git` in AUR.

### Gentoo

`ytmdl` can be installed in Gentoo by the following commands

```console
# First set up src_prepare-overlay (as root)
emerge -av --noreplace app-eselect/eselect-repository
eselect repository enable src_prepare-overlay
emaint sync -r src_prepare-overlay
# Finally emerge ytmdl (as root)
emerge -av --autounmask net-misc/ytmdl
```

Available in **src_prepare-overlay** [here](https://gitlab.com/src_prepare/src_prepare-overlay)

### Manual

`ytmdl` can be manually installed by the following command

```console
git clone https://github.com/deepjyoti30/ytmdl && cd ytmdl && sudo python setup.py install
```