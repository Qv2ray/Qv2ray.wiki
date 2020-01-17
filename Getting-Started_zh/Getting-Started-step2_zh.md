这篇文档将会指导你完成Qv2ray基本的配置。

## 第二步: 配置 `v2ray` 核心
在成功安装Qv2ray后，在真正使用Qv2ray之前，还需要基于v2ray核心完成一些必要的配置。

### 1. 下载安装 `v2ray` 核心文件

由于一些原因，Qv2ray本身并不包含V2ray的核心可执行文件，这些核心文件来自一个叫做`v2ray core`的项目，需要用户手动下载安装到指定位置。

如果你正在使用的Linux发行版拥有一个可以自动安装`v2ray`核心文件的包管理系统，那通过包管理安装Qv2ray是最好的选择，因为系统可以自动处理v2ray核心的更新。对于Arch Linux用户而言，你需要安装`v2ray`、`v2ray-geoip` 和 `v2ray-domain-list-community` 这三个软件就足够了；对于其他的发行版，请接着阅读下面的说明。

请前往[`v2ray/v2ray-core` 官方Release页面](https://github.com/v2ray/v2ray-core/releases)，并下载最新的符合当前系统版本的稳定版软件包。比如，64位Windows用户可以下载 `v2ray-windows-64.zip` ；Mac OS 用户可以下载`v2ray-macos.zip` ；大多数Linux用户可以下载 `v2ray-linux-64.zip`。

解压下载的压缩包到一个特定的位置。这个位置可以是任意的，但默认应该放在 `~/.qv2ray/vcore` 下。其中的`~`的意思是你用户名的“家目录”。你要确保在你解压到的文件夹下，这些文件是直接存在的。

```
geoip.dat   geosite.dat   v2ctl   v2ray
```

### 2. 让 Qv2ray 使用安装好的V2ray核心工作

点击“首选项”，在弹出窗口中设置vCore的路径为你V2ray二进制可执行程序的安装路径（并不是叫做v2ray的文件夹，而是叫做`v2ray`的二进制可执行程序），然后把assets路径设置为包含`geoip.dat` 和 `geosite.dat`这两个文件的文件夹目录。.

----------------------

[上一页](Getting-Started-step1_zh)

[下一页](Getting-Started-step3_zh)

