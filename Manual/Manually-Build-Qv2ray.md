# Building Qv2ray Manually

You *can* build Qv2ray manually, on the platform which our official version is not currently supported (yet).
These below are the steps.

**All the instructions below are written for Qv2ray v2 (`dev` or `version-v2` branch).** since Qv2ray v1 is no longer supported.

## 0. Dependencies

Please make sure you have already met all the dependency requirements.

- Qt version >= 5.13
  - Qt 5.14 is recommended
  - Even Qt 5.11 is the current LTS version, we do not provide support for the old versions of Qt.
  - We stopped supporting Qt 5.12, but building Qv2ray against 5.12 should not fail.

- gRPC & protobuf
  - prorogue is an mandatory dependency, where gRPC is not.
  - To build against gRPC, add CONFIG+=use_grpc when running qmake, see below.

- OpenSSL
  - The build may **not** fail if you don't have it since it's a **runtime dependency**.

- A compiler with std-c++17 nested namespace and inline variable support.
  - GCC-7 is known to be supported
  - MSVC at least VC14.2 


## 1. Obtaining Source Code
 There are various approaches to obtain the source code of Qv2ray. You can get it from:
- Source Control System: `git clone https://github.com/Qv2ray/Qv2ray`
- Directly download the source code of a branch (it’s not suggested for the lack of submodules’ metadata.)

## Build instructions

Assume you have Qt installed and currently configured the $PATH which can execute at lease `qmake --version` within the Terminal/Shell/Command Prompt, and you have used the SCM to download the source code, the directory is called `./Qv2ray`:

### Build Scripts
```bash
cd Qv2ray

mkdir build && cd build

# We currently use qmake build system. You can append extra arguments to this command,
# ---- 1. CONFIG+=no_increase_build_number can be used to prevent the auto-increment of Build.Counter
#         Which is the file we used to track the development version.
# ---- 2. 'DEFINES += QV2RAY_DEFAULT_VCORE_PATH=\\\"V2RAY_PATH\\\"' and
#         'DEFINES += QV2RAY_DEFAULT_VASSETS_PATH=\\\"ASSETS_PATH\\\"' can be used to tell Qv2ray, 
#         as the default value, it should be looking for the V2ray Core and Assets. 
#         Those two options must be used together.
qmake ..

# Begin to build Qv2ray, using concurrency 4.
#
For Linux/macOS users, please use `make -j4`
For Windows users, please use `mingw32-make -j4`
```

### Detailed explanation of scripts located within `./tools` subfolder.
#### For Linux Users
You should install grpc and protobuf using your distros' package manager:

- ArchLinux: `pacman -S grpc protobuf`

Then use ./tools/grpc_gen.sh to generate the files.

#### For macOS Users
You should have installed homebrew on macOS, which will be used to download grpc and protobuf packages.

- macOS build looks similar to the Linux build process, 
- However, you should use `./tools/deps_macOS.sh` instead of `gen_grpc.sh` for Linux.

The `deps_macOS.sh` will install grpc and protobuf automatically, after that, it calls `grpc_gen.sh` which does actually the same as what it on Linux behaves.

#### For Windows Users.
gRPC and protobuf on Windows platform, especially with MinGW compiler, is buggy, thus we provide pre-built binaries for Windows Users, those files are from MSys2 project repo.

Quite similar with macOS, Windows users should call `grpc_gen.bat` which extracts `gRPC-win32.tar.gz` to the `./libs` directory, and `protoc.exe` to generate those files, instead of `grpc_gen.sh`.

**Powershell is not suggested since it may contain some extra, but conflicted syntax.**