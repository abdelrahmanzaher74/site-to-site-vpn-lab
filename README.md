# Site-to-Site VPN Lab

Two offices joined over the Internet with an encrypted IPsec tunnel. The lab also captures the same traffic with and without encryption, to show what the Internet can see.

![Topology](images/topology.svg)

This is a lab. It runs in GNS3 on real Cisco IOS, not in a company network.

## What the Internet sees

Both captures are taken on the link between HQ and the Internet, while PC-HQ pings PC-BRANCH.

With encryption turned off, the same tunnel is plain GRE. Anyone on the path can read who talks to whom, and what they say:

```
192.168.10.10   192.168.20.10   ICMP   122  Echo (ping) request
192.168.20.10   192.168.10.10   ICMP   122  Echo (ping) reply
```

With IPsec, only the two routers show, and the content is encrypted:

```
198.51.100.2    203.0.113.2     ESP    170  ESP (SPI=0xe3572e12)
203.0.113.2     198.51.100.2    ESP    170  ESP (SPI=0xef654cec)
```

You can open both files in Wireshark: [without-ipsec.pcap](captures/without-ipsec.pcap) and [with-ipsec.pcap](captures/with-ipsec.pcap). IPsec also makes each packet larger, 170 bytes instead of 122.

## Settings

| Part | Setting |
| --- | --- |
| Key exchange | IKEv1 with a pre-shared key, AES-256, SHA-256, DH group 14 |
| Data | ESP with AES-256 and SHA-256, new keys with PFS group 14 |
| Tunnel | 172.16.0.0/30, a route-based tunnel (VTI) |
| Firewall | Each router accepts only IKE and ESP, and only from the other office |

## What was tested

| Test | Result | Output |
| --- | --- | --- |
| Ping from one office to the other | Works through the tunnel | [01](results/01-tunnel-up.txt) |
| Encryption counters | Packets are encrypted and decrypted, none skipped | [01](results/01-tunnel-up.txt) |
| Capture on the Internet side | Only ESP packets, no private address | [02](results/02-what-the-internet-sees.txt) |
| Wrong key on one side | The tunnel goes down, and returns with the right key | [03](results/03-wrong-key.txt) |

## How it works

The tunnel is built in two steps. First, the routers prove they know the same key and agree on a safe channel (IKE). Then they create the keys that protect the real traffic (IPsec).

The tunnel acts like a normal interface, so choosing what to encrypt is only a route:

```
interface Tunnel0
 tunnel source FastEthernet0/0
 tunnel mode ipsec ipv4
 tunnel destination 203.0.113.2
 tunnel protection ipsec profile LAB-IPSEC
!
ip route 192.168.20.0 255.255.255.0 Tunnel0
```

Encryption adds bytes to every packet. `ip mtu 1400` and `ip tcp adjust-mss 1360` leave room for them, so large packets are not split on the way.

The INTERNET router has no route to the private networks. If the tunnel is down, the offices cannot reach each other at all.

## Run it

You need GNS3 and your own Cisco IOS images. Images belong to Cisco, so none is included here.

1. Clone the repository to a short path, such as `C:\labs`. Dynamips on Windows does not start from a very long path.
2. Put your images in the GNS3 images folder, under `IOS`. HQ and BRANCH use `c7200-adventerprisek9-mz.153-3.XB12.image`, and INTERNET uses `c3725-adventerprisek9-mz.124-15.T14.image`. If yours have other names, change them in the `.gns3` file, which is plain text.
3. Open `gns3/site-to-site-vpn-lab.gns3`, start the three routers and wait about a minute. Then start the PCs and open their consoles right away. In GNS3 2.2.61 on Windows, a PC that is not opened in its first minute stops answering. If that happens, stop it and start it again.
4. On PC-HQ, run `ping 192.168.20.10`. The first pings can fail while the tunnel starts.
5. On HQ, run `show crypto isakmp sa` and `show crypto ipsec sa`.
6. To capture the traffic yourself, right-click the link between HQ and INTERNET and choose "Start capture".

The key in the configs, `LAB-ONLY-KEY`, is for this lab only.

## Limits

- This IOS image has no IKEv2, so the lab uses IKEv1 with AES-256, SHA-256 and DH group 14. For a new network, IKEv2 is the better choice.
- A pre-shared key is fine for two offices. With many offices, certificates are easier to manage.
