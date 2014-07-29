# STM32F4DISCOVERY eLua Setup
The following sections describe the elua build environment setup on Linux (Ubuntu 14.04 LTS) for stm32f4discovery board.

### eLua Build setup in Linux

You need a few packages installed to build eLua:

* **Toolchain**

Please refer to [Runtime Setup and Toolchain][1]. For more general information about eLua toolchains, please refer to [eLua Toolchain Instructions][2]. If you already have environment for Runtime and ARM toolchain binaries in the path, you may skip to following package installations.

* **lua**

Lua should be installed in your environment.

`sudo apt-get install lua5.1`

* **luarocks**

A simple package manager for Lua.

`sudo apt-get install luarocks`

* **luafilesystem, lpack, md5**

Lua modules needed by the elua builder.

```
sudo luarocks install luafilesystem
sudo luarocks install lpack
sudo luarocks install md5
```

* **nasm**

If you’re building for the i386 platform, you’ll also need *nasm*.

`sudo apt-get install nasm`

After installing these packages, please refer to [eLua Git Repository][3] for cloning the latest eLua version to build elau binary from source code. For more general information about other MCU boards and already built binaries, please refer to [eLua Download][4]

You may clone elua using [git][5]:

`git clone git@github.com:elua/elua.git`

### Configuring eLua











[1]: https://github.com/Ell-i/Runtime/wiki/Compiling-and-development-environment-setup
[2]: http://www.eluaproject.net/doc/master/en_toolchains.html
[3]: https://github.com/elua/elua
[4]: http://www.eluaproject.net/get-started/downloads
[5]: https://github.com/Ell-i/Wiki/wiki/Git-Tutorial