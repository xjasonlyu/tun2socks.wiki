![tun2socks](https://raw.githubusercontent.com/xjasonlyu/tun2socks/main/docs/logo.png)

# Welcome

Welcome to the official Wiki page for [xjasonlyu/tun2socks](https://github.com/xjasonlyu/tun2socks).

# QuickStart

- Download precompiled binary from [Releases](https://github.com/xjasonlyu/tun2socks/releases)

```sh
tun2socks --device tun://tun0 --proxy socks5://1.2.3.4:1080
```

## Usage

```text
Usage of tun2socks:
  -config string
    	YAML format configuration file
  -device string
    	Use this device [driver://]name
  -fwmark int
    	Set firewall MARK (Linux only)
  -interface string
    	Use network INTERFACE (Linux/MacOS only)
  -loglevel string
    	Log level [debug|info|warning|error|silent] (default "info")
  -mtu int
    	Set device maximum transmission unit (MTU)
  -proxy string
    	Use this proxy [protocol://]host[:port]
  -stats string
    	HTTP statistic server listen address
  -token string
    	HTTP statistic server auth token
  -udp-timeout int
    	Set timeout for each UDP session
  -version
    	Show version information and quit
```

# License

This software is released under the [GPL-3.0](https://github.com/xjasonlyu/tun2socks/blob/main/LICENSE) open-source license.
