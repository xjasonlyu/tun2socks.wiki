> ~~Due to the limitation of gVisor, tun2socks only supports x86_64 and ARM64 for now. Other architectures may become available in the future.~~

### Environments

Make sure the following dependencies are installed:

- Go 1.16+

### Building

Build and install the `tun2socks` binary:

```shell
make tun2socks
sudo cp ./build/tun2socks /usr/local/bin
```

Build for all architectures:

```shell
make all-arch
```
