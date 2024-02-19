## Linux

See also:

- <https://www.cyberciti.biz/faq/linux-ip-command-examples-usage-syntax/>
- <https://www.linode.com/docs/guides/how-to-use-the-linux-ip-command/>

The syntax is as follows to add an IPv4/IPv6 address:

```sh
ip addr add {ip_addr/mask} dev {interface}
```

## Darwin/BSD

### IPv4

```
ifconfig <interface> <address> netmask <netmask>
```

### IPv6

```
ifconfig <interface> inet6 <address> prefixlen <prefixlength>
```

## Windows

### IPv4

```
netsh interface ip set address <interface> static <address> <netmask>
```

### IPv6

```
netsh interface ipv6 add address <interface> static <address/prefixlength>
```