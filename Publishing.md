# Launchpad

## Docker

```
docker pull ubuntu:latest
docker run -v <host>:<container> -dit --name=ubuntu ubuntu:latest
docker exec -it ubuntu bash
```

## Setup

```
apt update
apt upgrade
```

```
apt install software-properties-common

apt install mc multitail nano vim
apt install curl zip unzip tar
apt install build-essential cmake debhelper devscripts git ninja-build

apt install python3 python3-pip python3-venv
pip3 install click matplotlib numpy
```

`~/.dput.cf`

```
[stftpitchshift]
fqdn = ppa.launchpad.net
method = ftp
incoming = ~jurihock/stftpitchshift
login = jurihock
allow_unsigned_uploads = 0
```

`gpg --import ...`

## Publish

```
./ubuntu.sh

debsign build-debian/stftpitchshift_<version>_source.changes
dput stftpitchshift build-debian/stftpitchshift_<version>_source.changes
```

# VCPKG

```
export VCPKG_FORCE_SYSTEM_BINARIES=arm

/opt/vcpkg/vcpkg integrate install

-DCMAKE_TOOLCHAIN_FILE=/opt/vcpkg/scripts/buildsystems/vcpkg.cmake
```