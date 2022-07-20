<details>
  <summary>/etc/openvpn/server/server.conf</summary>

  ```conf
local 172.31.26.94
port 943
proto udp
dev tun
ca ca.crt
cert server.crt
key server.key
dh dh.pem
auth SHA512
tls-crypt tc.key
topology subnet
server 10.8.0.0 255.255.255.0
ifconfig-pool-persist ipp.txt

push "dhcp-option DNS 8.8.8.8"
push "dhcp-option DNS 8.8.4.4"

keepalive 10 120
cipher AES-256-CBC
user nobody
group nogroup
persist-key
persist-tun
verb 3
route 192.168.69.0 255.255.255.0
push "route 192.168.69.0 255.255.255.0"
  ```
</details>

<details>
  <summary>netstat -rn</summary>

```
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         172.31.16.1     0.0.0.0         UG        0 0          0 eth0
10.8.0.0        0.0.0.0         255.255.255.0   U         0 0          0 tun0
172.31.0.2      172.31.16.1     255.255.255.255 UGH       0 0          0 eth0
172.31.16.0     0.0.0.0         255.255.240.0   U         0 0          0 eth0
172.31.16.1     0.0.0.0         255.255.255.255 UH        0 0          0 eth0
192.168.69.0    10.8.0.5        255.255.255.0   UG        0 0          0 tun0

```
Manually added route with:  `sudo ip route add 192.168.69.0/24 via 10.8.0.5`
</details>

<details>
  <summary>pinging OpenVPN client from OpenWRT LAN</summary>

```
PING 10.8.0.4 (10.8.0.4): 56 data bytes
64 bytes from 10.8.0.4: icmp_seq=0 ttl=63 time=13.682 ms
64 bytes from 10.8.0.4: icmp_seq=1 ttl=63 time=13.774 ms
64 bytes from 10.8.0.4: icmp_seq=2 ttl=63 time=13.907 ms
64 bytes from 10.8.0.4: icmp_seq=3 ttl=63 time=14.743 ms
```
</details>

<details>
  <summary>traceroute OpenWRT LAN from ec2 instance `192.168.69.181`</summary> 

```
traceroute 192.168.69.181
traceroute to 192.168.69.181 (192.168.69.181), 30 hops max, 60 byte packets
 1  * * *
 2  * * *
 3  * * *
 4  * * *
 5  * * *
 6  *
```
</details>

![Diagram drawio](https://user-images.githubusercontent.com/63530023/179905931-9b5155d8-ead8-4e30-b789-b125bf8a6411.png)
