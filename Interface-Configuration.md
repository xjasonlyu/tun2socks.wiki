# IPv4

## Linux/Darwin/FreeBSD/OpenBSD

```
ifconfig <interface> <address> netmask <netmask>
```

## Linux (iproute2)

```
ip addr add <address/prefixlength> dev <interface>
```

## Windows

```
netsh interface ip set address <interface> static <address> <netmask>
```

# IPv6

## Linux

```
ifconfig <interface> add <address/prefixlength>
```

## Darwin/FreeBSD/OpenBSD

```
ifconfig <interface> inet6 <address> prefixlen <prefixlength>
```

### Windows

```
netsh interface ipv6 add address <interface> static <address/prefixlength>
```