# IPv4

## Linux

```
route add -net <network_address> netmask <netmask> <interface>
```

## Linux (iproute2)

```
ip route add <network_address/prefixlength> dev <interface>
```

## Darwin

```
route add <network_address/prefixlength> -interface <interface>
```

## FreeBSD/OpenBSD

```
route add <network_address/prefixlength> <local_address>
```

## Windows

```
netsh routing ip add persistentroute <network_address> <netmask> <interface> <local_address>
```

# IPv6

## Linux

```
route add -A inet6 <network_address/prefixlength> <interface>
```

## Linux (iproute2)

```
ip route add <network_address/prefixlength> dev <interface>
```

## Darwin

```
route add -inet6 <network_address/prefixlength> -interface <interface>
```

## FreeBSD

```
route add -inet6 <network_address/prefixlength> <local_address>
```

## OpenBSD

```
route add -inet6 <network_address> <local_address> -prefixlen <prefixlength>
```

## Windows

```
netsh interface ipv6 add route <network_address/prefixlength> <interface>
```
