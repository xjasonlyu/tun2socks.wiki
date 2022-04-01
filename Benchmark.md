# Introduce

Host connects to iPerf server with a 10G network card

### Platform A (Host)

Docker container

- **OS**: Arch Linux
- **CPU**: Intel(R) Core(TM) i5-10500 CPU @ 3.10GHz
- **Interfaces**:
  - eth0: 172.17.0.3

```
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.17.0.3  netmask 255.255.0.0  broadcast 172.17.255.255
        ether 02:42:ac:11:00:03  txqueuelen 0  (Ethernet)
        RX packets 862435  bytes 112455267 (107.2 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1215554  bytes 11083124435 (10.3 GiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

### Platform B (iPerf3 Server)

Physical machine

- **OS**: Synology Linux
- **CPU**: Intel(R) Atom(TM) CPU C3538 @ 2.10GHz
- **Servers**:
  - Socks5 server listen on: `0.0.0.0:1080`
  - iPerf3 server listen on: `0.0.0.0:5201`
- **Interfaces**:
  - ovs_eth4: 192.168.0.1
  - ovs_eth5: 192.168.1.1

```
ovs_eth4  Link encap:Ethernet  HWaddr 6C:92:BF:32:4C:2E  
          inet addr:192.168.0.1  Bcast:192.168.0.7  Mask:255.255.255.248
          UP BROADCAST RUNNING MULTICAST  MTU:9000  Metric:1
          RX packets:1549731 errors:0 dropped:0 overruns:0 frame:0
          TX packets:747607 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:56500520306 (52.6 GiB)  TX bytes:274417116 (261.7 MiB)

ovs_eth5  Link encap:Ethernet  HWaddr 6C:92:BF:32:4C:2F  
          inet addr:192.168.1.1  Bcast:192.168.1.7  Mask:255.255.255.248
          UP BROADCAST RUNNING MULTICAST  MTU:9000  Metric:1
          RX packets:21290414 errors:0 dropped:0 overruns:0 frame:0
          TX packets:12056862 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:240109208206 (223.6 GiB)  TX bytes:8133459597 (7.5 GiB)
```

# Pre-configuration

We create TUN interface on Host.

- IP: 198.18.0.1
- MTU: 9000

```
tun0: flags=4305<UP,POINTOPOINT,RUNNING,NOARP,MULTICAST>  mtu 9000
        inet 198.18.0.1  netmask 255.254.0.0  destination 198.18.0.1
        unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 500  (UNSPEC)
        RX packets 1290355  bytes 63071148 (60.1 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 2059447  bytes 11076291809 (10.3 GiB)
        TX errors 0  dropped 14 overruns 0  carrier 0  collisions 0
```

# Benchmark

## Raw Speed

First, we test raw connection speed from Host to server using iperf3. And it reaches about >9 Gbits/sec (as expected).

```
$ iperf3 -c 192.168.0.1 -R
Connecting to host 192.168.0.1, port 5201
Reverse mode, remote host 192.168.0.1 is sending
[  5] local 172.17.0.3 port 50190 connected to 192.168.0.1 port 5201
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-1.00   sec  1.09 GBytes  9.34 Gbits/sec                  
[  5]   1.00-2.00   sec  1.10 GBytes  9.41 Gbits/sec                  
[  5]   2.00-3.00   sec  1.10 GBytes  9.41 Gbits/sec                  
[  5]   3.00-4.00   sec  1.10 GBytes  9.41 Gbits/sec                  
[  5]   4.00-5.00   sec  1.10 GBytes  9.41 Gbits/sec                  
[  5]   5.00-6.00   sec  1.10 GBytes  9.41 Gbits/sec                  
[  5]   6.00-7.00   sec  1.10 GBytes  9.41 Gbits/sec                  
[  5]   7.00-8.00   sec  1.10 GBytes  9.41 Gbits/sec                  
[  5]   8.00-9.00   sec  1.10 GBytes  9.41 Gbits/sec                  
[  5]   9.00-10.00  sec  1.09 GBytes  9.41 Gbits/sec                  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  10.9 GBytes  9.41 Gbits/sec   11             sender
[  5]   0.00-10.00  sec  10.9 GBytes  9.40 Gbits/sec                  receiver

iperf Done.
```

## badvpn-tun2socks

# Summary

