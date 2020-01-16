# 手动构建Qv2ray项目

除了用各种包管理工具或用直接下载二进制包的方法安装软件外，你当然可以手动构建Qv2ray项目。当你希望在我们目前尚不支持的平台上使用Qv2ray时，这一方法尤其有用。

请按照下面的步骤操作。

**下面的安装指导都是为 Qv2ray v2 (`dev` 或 `version-v2` 分支) 而写的。** 因为Qv2ray v1已经不再支持了。

## 0. 依赖

请确保你已经拥有全部需要的依赖，然后再开始源码构建过程。

- Qt 版本 >= 5.12
  - Qt 5.12、5.13和5.14是推荐的版本
  - 即使Qt 5.11是目前的LTS版本，我们也不对旧版的Qt提供支持。

- gRPC 和 protobuf
  - 如果你想使用`dev`版本那么就需要这两个包。在`version-v1`分支中并不需要这两个依赖。

- OpenSSL
  - 注意：因为OpenSSL是一个 **运行时依赖** ，所以缺少OpenSSL将 **不会** 影响编译。

- 支持c++11的编译器，如clang, GCC 或 MinGW 等。

## 1. 获取源代码
 
 获取Qv2ray源代码的途径是很多的。你可以从如下途径得到源码：

- Github: `git clone https://github.com/lhy0403/Qv2ray`
- 最新的Release: 去下载最新版本[GitHub release](https://github.com/lhy0403/Qv2ray/releases/latest)的 `Source Code` 项目。
- 直接从某个分支下载源码。（并不推荐，因为这种方法下载的源码可能缺乏子模块的信息）

## 2. 构建指导

假设你已经安装了Qt，然后把你的终端/shell的环境变量设置成了至少可以直接执行 `qmake --version` 的状态。然后你已经使用SCM下载了Qv2ray的源代码，并把它保存到了一个叫做 `./Qv2ray` 的文件夹中。

### 构建命令

```bash
cd Qv2ray

# 为了构建Qv2ray，一定要生成gRPC和Protobuf的头文件，api子系统需要这些文件。
#
对 Linux 用户: ./tools/gen_grpc.sh
对 macOS 用户: ./tools/deps_macOS.sh
对 Windows 用户: .\tools\grpc_gen.bat
#
# 执行了上面的shell代码后，在./lib文件夹下将会生成4个文件。
# 如果感兴趣的话，可以阅读下面的代码。下面的这些代码是你刚刚执行的shell脚本的细节。

mkdir build && cd build

# 我们目前使用qmake构建系统。你可以给这个指令添加额外的参数，
# ---- 1. CONFIG+=no_increase_build_number can be used to prevent the auto-increment of Build.Counter
#         我们用这个文件来跟踪开发的版本。
# ---- 2. 'DEFINES += QV2RAY_DEFAULT_VCORE_PATH=\\\"V2RAY_PATH\\\"' 和
#         'DEFINES += QV2RAY_DEFAULT_VASSETS_PATH=\\\"ASSETS_PATH\\\"' 可以用来设置Qv2ray搜寻V2ray Core和Assets的路径。
#         这两个选项必须一起使用。

qmake ..

# 开始使用并行的4个线程来构建Qv2ray。
#
对 Linux/macOS 用户，请使用 `make -j4`
对 Windows 用户，请使用 `mingw32-make -j4`
```

### 对`./tools`子文件夹下面的脚本的详细解释

#### Linux环境

你需要使用当前发行版的包管理工具安装grpc和protobuf：

- ArchLinux: `pacman -S grpc protobuf`

然后使用./tools/grpc_gen.sh来生成所需的文件。

#### mac环境

在macOS上，你应该已经装好了homebrew。你可以用它来安装grpc和protobuf软件包。

- macOS 大体上和Linux构建的过程是相似的，
- 然而, 在mac上你需要运行 `./tools/deps_macOS.sh` 而不是Linux上的 `gen_grpc.sh`。

`deps_macOS.sh` 将会自动地安装 grpc 和 protobuf。 在此之后，它会运行 `grpc_gen.sh` 执行和Linux一样的操作。相当于在生成安装文件之前取代了Linux用包管理手动安装依赖软件包的过程。

#### Windows环境

gRPC和protobuf有windows平台的版本，但存在许多问题，特别是针对MinGW平台而言。因此我们为Windows用户提供已经构建好的二进制依赖库。这些依赖文件源自MSys2项目的仓库。

Windows用户需要执行 `grpc_gen.bat` 文件，它会解压 `gRPC-win32.tar.gz` 到 `./libs` 文件夹，这一点和macOS十分相似。然后运行 `protoc.exe` 来生成构建所需的文件，而不是 `grpc_gen.sh`。

**不建议使用Powershell来运行脚本，因为它可能会包含一些额外的冲突语法，使脚本不能够正常运行。**
