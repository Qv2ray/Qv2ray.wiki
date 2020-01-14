This document will guide you through the basic setup of Qv2ray.

## Table of Contents
* [Step 1: Getting Qv2ray Distribution](#step-1-getting-qv2ray-distribution)
* [Step 2: Configuring `v2ray` Core](#step-2-configuring-v2ray-core)
* [Step 3: Importing Hosts into Qv2ray](#step-3-importing-hosts-into-qv2ray)
* [Step 4: Configuring Browsers / Softwares to Use Qv2ray](#step-4-configuring-browsers--softwares-to-use-qv2ray)
* [Further Steps](#further-steps)
* [Troubleshooting](#troubleshooting)

## Step 1: Getting Qv2ray Distribution
To get started with Qv2ray, you should first obtain a release of Qv2ray. 

### 1. GitHub Release Binary File
Downloading stable release binary from [Qv2ray GitHub Release](https://github.com/lhy0403/Qv2ray/releases) is favored for **Windows** and **macOS** users. This is also suitable for users of Linux distributions where Qv2ray is not officially packaged. 

Do as the follows:
1. Open [Qv2ray GitHub Release Page](https://github.com/lhy0403/Qv2ray/releases) in a web browser.
2. Choose a version from the releases. Or, optionally, you may use the [Latest Release](https://github.com/lhy0403/Qv2ray/releases/latest).
3. Choose in Assets according to your platform and download it! For example:
   - For Windows 64bit Users: `Qv2ray-refs.tags.*******-win64.zip`
   - For Linux 64bit Users: `Qv2ray-refs.tags.*******-linux.AppImage`
   - For macOS Users: `Qv2ray-refs.tags.*******-macOS.tar.gz`

Where `*******` is the version of that release.

### 2. GitHub Actions Artifact
If you are fed up with the functionalities of stable versions and willing to try out new features in development, you may download artifacts from GitHub Actions:

1. Open [Qv2ray GitHub Actions Page](https://github.com/lhy0403/Qv2ray/actions) in your web browser.
2. Choose a recent and successful (displayed as ✔️) build and click on it. You should be taken to the detail page of that GitHub Build. Here's [an example](https://github.com/lhy0403/Qv2ray/commit/de88bfc69e50bf7c4ce034756720bf06df42612a/checks?check_suite_id=377218225).
3. Click on **Artifacts** drop-down menu to expand it, and then choose binaries according to your platform.

### 3. Getting From Package Control

#### Arch Linux
You may acquire officially maintained `PKGBUILD` file from AUR (Arch User Repository, https://aur.archlinux.org/), which will instruct the build process of Qv2ray.

##### Getting from AUR, using an AUR Helper
You may use an AUR helper such as `yay`, `yaourt`, `pikaur` and so on to automatically handle the build process of AUR packages. 

> :information_source: NOTE: The following example is utilizing `yay`. For other AUR helpers, check the usage in respective documentations.

First, you may try searching `qv2ray` in AUR:
```bash
$ yay -Ss qv2ray
aur/qv2ray-dev-git 1.99.4.r47514d2-1 (+2 0.98%) 
    Qt cross platform v2ray GUI client (Dev branch build release)
aur/qv2ray 1.3.8.0-1 (+4 1.23%) 
    Qt cross platform v2ray GUI client
```

Then, choose the adequate version of Qv2ray to install. There are two versions available:
1. **Stable version**, with package name `qv2ray`. This package is built from the `master` branch of Git repository, and shall be stable enough for cautious users. 
2. **Development version**, with package name `qv2ray-dev-git`. This package is built from the `dev` branch of Git repository. Along with the newest features and improvements, there are potential risks for using an unstable distribution. 

> :warning:  NOTES FOR "STABLE" VERSION 1:
> 
> With the release of Qv2ray `v1.99.4` (`v2 Alpha 4`), the "stable" version `v1.3.8.0`, will not be maintained for a very long time. We'd suggest users try `qv2ray-dev-git` in order to push forward the development process of our project. However, patches of crucial bugs in `v1.3.8.0` will be back-ported, if the team members are free.

Choose according to your actual situation. Here, we choose to install `qv2ray-dev-git`:
```bash
$ yay -S qv2ray-dev-git
```

Qv2ray will be ready to use after finishing the command.

##### Getting from AUR, the hard way
Clone the AUR repository (`qv2ray-dev-git` as an example):
```bash
$ git clone https://aur.archlinux.org/qv2ray-dev-git.git
```

Enter `PKGBUILD` folder:
```bash
$ cd qv2ray-dev-git
```

Build Qv2ray:
```bash
$ makepkg -sf
```

Install the generated package after building:
```bash
$ sudo pacman -U qv2ray-dev-git-v1.99.4.2550-1-x86_64.pkg.tar.zst
```

You are done.
### Building From Source


## Step 2: Configuring `v2ray` Core
After a correct and successful installation of Qv2ray onto your system, it is necessary to configure Qv2ray on v2ray core files before actually using it. 

### 1. Download & Install the `v2ray` core files
Due to some political reasons, Qv2ray itself *does not* include a distribution of `v2ray` executable files, namely the v2ray core, and most of the time it it required for user themselves to download them.

If you are using a distribution whose package manager can handle `v2ray` core and assets, it is usually the best to install through package manager, since the system will handle the automatic upgrade of v2ray core. For Arch Linux users, you may install `v2ray`, `v2ray-geoip` and `v2ray-domail-list-community` packages, and that's enough. For other distributions, please read below:

Go to [the official GitHub Release page of `v2ray/v2ray-core`](https://github.com/v2ray/v2ray-core/releases) and check the most recent stable build. Choose according to your platform in the asset files. For example, Windows 64-bit users may download `v2ray-windows-64.zip`, Mac OS users may download `v2ray-macos.zip`, and for most of the Linux users, `v2ray-linux-64.zip`.

Extract the v2ray core files into a fixed position. As a default, it is suggested to extract the files into `~/.qv2ray/vcore`, where `~` means the home directory of your username. Make sure that these files exists directly in your directory:
```
geoip.dat   geosite.dat   v2ctl   v2ray
```

### 2. Configure Qv2ray to use the installed core


## Step 3: Importing Hosts into Qv2ray
> TODO: Expand the stub

## Step 4: Configuring Browsers / Softwares to Use Qv2ray
> TODO: Expand the stub

## Further Steps
> TODO: Expand the stub

## Troubleshooting
> TODO: Expand the stub