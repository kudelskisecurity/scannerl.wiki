Content:
* [Erlang/OTP installation](#erlang-installation)
* [Scannerl packages](scannerl-packages)
  * [Ubuntu/Debian](#ubuntu-debian)
  * [Arch linux](#arch-linux)
  * [Opensuse/Centos/Redhat](#opensuse-centos-redhat)
* [Build scannerl from source](#build-scannerl-from-source)
* [Install from source on specific distributions](#install-from-source-on-specific-distributions)
  * [Ubuntu/Debian](#ubuntu-debian)
  * [Arch linux](#arch-linux)
  * [Kali](#kali)

---

You need to have Erlang/OTP (at least v.18) installed in order to use or build scannerl.

Scannerl has been tested on Ubuntu 16.04, Debian stretch and testing, Arch linux and Kali. It should also build and run in any other linux distributions.

# Erlang installation

Scannerl needs Erlang/OTP version v.18 at least in order to run.
The current installed version can be checked with
```bash
$ erl -eval 'erlang:display(erlang:system_info(otp_release)), halt().' -noshell
```

Erlang/OTP can be installed by
* using your distribution packaging system
* using Erlang/OTP official packages (see [Erlang downloads](https://www.erlang-solutions.com/resources/download.html))
* using [kerl](https://github.com/kerl/kerl) which allows to have multiple versions of Erlang/OTP in parallel (a bit like virtualenv for Python).

If no package is available for your platform (or it is using an incompatible version), use [kerl](https://github.com/kerl/kerl):
```bash
$ curl -O https://raw.githubusercontent.com/kerl/kerl/master/kerl
$ chmod +x kerl
$ ./kerl build 20.1 20.1
$ ./kerl install 20.1 ~/.kerl/20.1
```

That version of Erlang/OTP needs to be activated (for the current shell only) with `source ~/.kerl/20.1/activate`.

# Scannerl packages

## Debian/Ubuntu

DEB Packages are available in the [releases](https://github.com/kudelskisecurity/scannerl/releases).

## Arch linux

Scannerl is available on aur
* [scannerl](https://aur.archlinux.org/packages/scannerl/)
* [scannerl-git](https://aur.archlinux.org/packages/scannerl-git/)

## Opensuse/Centos/Redhat

RPM packages (Opensuse, Centos, Redhat) are available under https://build.opensuse.org/package/show/home:chapeaurouge/scannerl.

# Build scannerl from source

```bash
$ git clone https://github.com/kudelskisecurity/scannerl.git
$ cd scannerl
$ ./build.sh
```

# Install from source on specific distributions

## Debian/Ubuntu

```bash
$ sudo apt install erlang erlang-src rebar
```

Then build scannerl (see [above](#build-scannerl-from-source))

## Arch linux

It can also be installed from source directly:
```bash
$ sudo pacman -S erlang-nox rebar git openssh
```

Then build scannerl (see [above](#build-scannerl-from-source))

## Kali

Install dependencies
```bash
$ sudo apt install libssl-dev automake autoconf libncurses5-dev
```

Install [rebar](https://github.com/rebar/rebar)
```bash
$ cd /tmp
$ git clone git://github.com/rebar/rebar.git; cd rebar
$ ./bootstrap
$ sudo cp rebar /usr/local/bin/rebar
```

Install [kerl](https://github.com/kerl/kerl) and Erlang/OTP 20.1
```bash
$ cd /tmp
$ curl -O https://raw.githubusercontent.com/kerl/kerl/master/kerl
$ chmod +x kerl
$ sudo cp kerl /usr/local/bin/kerl
$ kerl build 20.1 20.1
$ sudo mkdir /opt/kerl; sudo chown -R $USER /opt/kerl
$ kerl install 20.1 /opt/kerl/20.1
```

Then build scannerl
```bash
$ source /opt/kerl/20.1/activate
$ git clone https://github.com/kudelskisecurity/scannerl.git
$ cd scannerl
$ ./build.sh
```

Finally create a wrapper which will activate Erlang/OTP version 20.1 and call scannerl.
Replace `<path-to-scannerl-git-tree>` with the location where scannerl was built.
```bash
$ sudo -s
$ cat > /usr/local/bin/scannerl << _EOF
#!/bin/bash
source /opt/kerl/20.1/activate
<path-to-scannerl-git-tree>/scannerl
_EOF
$ sudo chmod +x /usr/local/bin/scannerl
```