## Dependencies

Make sure the following dependencies are installed:

- Go >= 1.22
- git
- make

## Install

Simply use `go install`

```shell
go install github.com/xjasonlyu/tun2socks/v2@latest
```

## Build

Clone the project source code.

```shell
git clone https://github.com/xjasonlyu/tun2socks.git
```

Build and install the `tun2socks` binary.

```shell
make tun2socks
sudo cp ./build/tun2socks /usr/local/bin
```

Or build for all architectures.

```shell
make all-arch
```
