This document will guide you through the basic setup of Qv2ray.

## Step 1: Getting Qv2ray Distribution

To get started with Qv2ray, you should first obtain a release of Qv2ray. 

### 1. GitHub Release Binary File
Downloading stable release binary from [Qv2ray GitHub Release](https://github.com/lhy0403/Qv2ray/releases) is favored for **Windows** and **macOS** users. This is also suitable for users of Linux distributions where Qv2ray is not officially packaged, in `AppImage` format.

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

#### i. Arch Linux

You may acquire officially maintained `PKGBUILD` file from AUR (Arch User Repository, https://aur.archlinux.org/), which will instruct the build process of Qv2ray.

##### a. Install directly from `archlinuxcn` (recommended)
We have made ourselves into `archlinuxcn` repository. If you are already using it, simply type in your terminal:
```shell
sudo pacman -Syy qv2ray
```

And that shall be done. You may also want to install `v2ray` package group afterwards.

##### b. Getting from AUR, using an AUR Helper

You may use an AUR helper such as `yay`,  `yaourt`,  `pikaur` and so on to automatically handle the build process of AUR packages. 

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
> With the release of Qv2ray `v1.99.5` (`v2 RC 2`), the "stable" version `v1.3.8.0`, will not be maintained for a very long time. We'd suggest users try `qv2ray-dev-git` in order to push forward the development process of our project. However, patches of crucial bugs in `v1.3.8.0` will be back-ported, if the team members are free.

Choose according to your actual situation. Here, we choose to install `qv2ray-dev-git`:
```bash
$ yay -S qv2ray-dev-git
```

Qv2ray will be ready to use after finishing the command.

##### c. Getting from AUR, the hard way

```bash
# 1. Clone the AUR repository (`qv2ray-dev-git` as an example):
$ git clone https://aur.archlinux.org/qv2ray-dev-git.git

# 2. Enter `PKGBUILD` folder:
$ cd qv2ray-dev-git

# 3. Build Qv2ray:
$ makepkg -sf

# 4. Install the generated package after building:
$ sudo pacman -U qv2ray-dev-git-v1.99.4.2550-1-x86_64.pkg.tar.zst
```

You are done.

### 4. Getting from App Stores
#### Flathub (highly recommended for all distros user)

1. Download and set up flatpak by following their [guide](https://flatpak.org/setup/).
2. Install Qv2ray.

```bash
$ flatpak install com.github.Qv2ray
```

**Warning! You shouldn't change the default vcore path because of the sandbox permission.**

### 5. Building From Source

- Please refer to [Manually-Build-Qv2ray](Manually-Build-Qv2ray) Page.

--------------------------

[Next Page](Getting-Started-step2)

