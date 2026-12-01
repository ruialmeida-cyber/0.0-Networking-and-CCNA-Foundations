# Home Network Architecture and LAN Case Study

## 1. Project Overview

A practical investigation of a real home Local Area Network (LAN), conducted from a Windows computer using built-in PowerShell networking tools.

The objective was to investigate how a computer connects to a local network, obtains its IP configuration, communicates with its default gateway, resolves domain names and reaches external networks.

This project forms part of my Networking and CCNA Foundations learning pathway.

## 2. Objectives

- Identify active and disconnected network adapters.
- Examine IPv4 addressing and subnet configuration.
- Identify the default gateway and DHCP server.
- Inspect DNS configuration and test name resolution.
- Examine the ARP and IPv4 neighbour table.
- Understand the IPv4 routing table.
- Test local and external connectivity.
- Use traceroute to investigate the path towards an external destination.
- Perform basic network troubleshooting.
- Document technical observations and interpret results.

## 3. Lab Environment

| Component | Details |
|---|---|
| Computer | Dell OptiPlex 9020 |
| Processor | Intel Core i7 |
| RAM | 16 GB |
| Operating system | Windows |
| Active connection | Wi-Fi |
| Wireless adapter | Realtek 8811CU Wireless LAN 802.11ac USB NIC |
| Ethernet adapter | Intel I217-LM |
| Virtualisation | Hyper-V and VirtualBox |

The computer was connected through Wi-Fi during the investigation. The physical Ethernet adapter was disconnected.

## 4. Network Topology

The logical topology identified during the investigation:

```text
                  Internet
                     |
                ISP Network
                     |
             Home Router / Gateway
                  192.168.1.1
                     |
                   Wi-Fi
                     |
              Windows Computer
                  192.168.1.134
```

The physical arrangement of the router and any separate optical network terminal (ONT) was not verified. This diagram represents the observed logical network path, not a confirmed physical installation.

---

# 5. Practical Investigation and Evidence

All investigations were conducted using Windows PowerShell.

MAC addresses and the original Wi-Fi network name have been omitted from this public documentation. The private IPv4 addresses have been retained because they are useful for demonstrating the actual network configuration and are not directly routable over the public Internet.

## 5.1 Network Adapter Discovery

**Command:**

```powershell
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, MacAddress, LinkSpeed
```

**Observed results:**

| Adapter | Description | Status | Link speed |
|---|---|---|---|
| WiFi | Realtek 8811CU Wireless LAN 802.11ac USB NIC | Up | 433.3 Mbps |
| Ethernet 5 | Intel I217-LM | Disconnected | 0 bps |
| Hyper-V virtual adapters | Virtual network interfaces | Up | 10 Gbps |
| Ethernet 4 | VirtualBox Host-Only | Up | 1 Gbps |

**Analysis:**

The Realtek wireless adapter was the active physical network connection. The Intel Ethernet adapter was disconnected.

Hyper-V and VirtualBox had created additional virtual network interfaces.

The 433.3 Mbps figure represents the negotiated Wi-Fi link speed, not actual Internet throughput. Virtual adapter speeds do not represent physical network capacity.

## 5.2 IP Configuration

**Command:**

```powershell
Get-NetIPConfiguration
```

**Observed results:**

| Parameter | Value |
|---|---|
| Active interface | WiFi |
| IPv4 address | `192.168.1.134` |
| Default gateway | `192.168.1.1` |
| DNS server 1 | `1.1.1.1` |
| DNS server 2 | `8.8.8.8` |

The computer was using the `192.168.1.0/24` local IPv4 network.

The Hyper-V interfaces had separate IP configurations associated with virtual networks.

## 5.3 IPv4 Addressing and Subnetting

**Command:**

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
Format-Table InterfaceAlias, IPAddress, PrefixLength, PrefixOrigin
```

**Observed results:**

| Interface | IPv4 address | Prefix |
|---|---|---|
| WiFi | `192.168.1.134` | /24 |
| Hyper-V | `172.18.144.1` | /20 |
| Hyper-V | `172.21.240.1` | /20 |
| Hyper-V | `172.24.96.1` | /20 |
| VirtualBox Host-Only | `169.254.150.15` | /16 |
| Ethernet | `169.254.93.161` | /16 |
| Loopback | `127.0.0.1` | /8 |

**Subnet calculation:**

```text
IP address:     192.168.1.134
Prefix length:  /24
Subnet mask:    255.255.255.0
Network ID:     192.168.1.0
Broadcast:      192.168.1.255
Usable hosts:   254
```

A `/24` subnet provides 256 total IPv4 addresses, conventionally allowing 254 host addresses.

The Hyper-V interfaces used `/20` networks with subnet mask `255.255.240.0`.

The `169.254.0.0/16` addresses are IPv4 link-local addresses (APIPA). Their presence on disconnected or host-only interfaces does not automatically indicate a fault.

## 5.4 DHCP Investigation

**Command:**

```powershell
Get-CimInstance Win32_NetworkAdapterConfiguration |
Where-Object {$_.Description -like '*Realtek 8811CU*'} |
Format-List Description,DHCPEnabled,DHCPServer,DHCPLeaseObtained,DHCPLeaseExpires,IPAddress,IPSubnet,DefaultIPGateway
```

**Observed results:**

| Parameter | Value |
|---|---|
| DHCP enabled | True |
| DHCP server | `192.168.1.1` |
| IPv4 address | `192.168.1.134` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.1.1` |
| Lease obtained | 1 December 2026, 12:11 |
| Lease expires | 2 December 2026, 12:11 |

**Analysis:**

The computer obtained its IPv4 configuration through DHCP.

The DHCP server and default gateway shared the same address. This strongly suggests that the gateway device also provides DHCP services, although its internal configuration was not independently inspected.

The observed lease duration was approximately 24 hours.

The DHCP process follows the DORA sequence:

1. Discover
2. Offer
3. Request
4. Acknowledge

## 5.5 DNS Configuration and Resolution

**Configured DNS servers:**

```powershell
Get-DnsClientServerAddress -InterfaceAlias WiFi -AddressFamily IPv4
```

Observed configuration:

```text
1.1.1.1
8.8.8.8
```

These addresses correspond to Cloudflare and Google Public DNS.

**Explicit DNS query:**

```powershell
Resolve-DnsName cisco.com -Type A -Server 1.1.1.1
```

**Observed result:**

```text
Name:    cisco.com
Type:    A
Address: 72.163.4.185
```

The explicit query to `1.1.1.1` successfully returned an IPv4 address.

**Default DNS query:**

```powershell
Resolve-DnsName cisco.com -Type A
```

This query also returned `72.163.4.185`.

**DNS cache inspection:**

```powershell
Get-DnsClientCache | Where-Object {$_.Entry -eq "cisco.com"}
```

The cache contained:

```text
Data: 72.163.4.185
Remaining TTL: 416 seconds
```

**Analysis:**

DNS resolution was successful.

The explicit query demonstrated successful resolution through the specified Cloudflare resolver.

The default query may have been answered from the local cache, so it does not independently establish which configured DNS server answered.

The DNS cache confirms that a result was stored locally, but does not identify which resolver originally supplied it.

## 5.6 ARP and IPv4 Neighbour Table

**Command:**

```powershell
Get-NetNeighbor -InterfaceAlias WiFi -AddressFamily IPv4 |
Format-Table IPAddress, LinkLayerAddress, State
```

**Observed entries:**

| IPv4 address | State |
|---|---|
| `192.168.1.1` | Reachable |
| `192.168.1.130` | Stale |

MAC addresses have been omitted from this public documentation.

The table also contained broadcast and multicast entries.

**Analysis:**

The Windows IPv4 neighbour table associates local IPv4 addresses with their corresponding link-layer addresses.

For IPv4, this address-resolution function is performed by the Address Resolution Protocol (ARP).

The gateway's entry was initially shown as Reachable.

The other local address appeared with changing neighbour states during the investigation.

Neighbour states are dynamic. A Stale entry does not mean that a device is offline.

For destinations outside the local subnet, the computer normally resolves the MAC address of its default gateway rather than the MAC address of the remote Internet destination.

IPv6 uses a separate mechanism called Neighbour Discovery Protocol (NDP), which was not investigated in this project.

## 5.7 Interface Metrics and DHCP Status

**Command:**

```powershell
Get-NetIPInterface -AddressFamily IPv4 |
Format-Table InterfaceAlias, Dhcp, ConnectionState, InterfaceMetric
```

**Observed results:**

| Interface | DHCP | Connection state | Metric |
|---|---|---|---:|
| WiFi | Enabled | Connected | 35 |
| Ethernet 5 | Enabled | Disconnected | 5 |
| Hyper-V interfaces | Disabled | Connected | 15 / 5000 |
| VirtualBox Host-Only | Disabled | Connected | 25 |

**Analysis:**

The physical Ethernet adapter had a lower interface metric than Wi-Fi but was disconnected.

Therefore, the lower metric alone did not make Ethernet the active connection.

Windows route selection first considers the longest matching destination prefix. Where routes have the same prefix length, their effective metrics are compared. The effective metric incorporates the route metric and interface metric.

This explains why the disconnected Ethernet interface was not being used despite its lower interface metric.

## 5.8 IPv4 Routing Table

**Command:**

```powershell
route print -4
```

**Principal observed default route:**

```text
Network Destination: 0.0.0.0
Netmask:             0.0.0.0
Gateway:             192.168.1.1
Interface:           192.168.1.134
Metric:              35
```

**Other relevant networks:**

| Network | Purpose |
|---|---|
| `192.168.1.0/24` | Home LAN |
| `172.18.144.0/20` | Hyper-V virtual network |
| `172.21.240.0/20` | Hyper-V virtual network |
| `172.24.96.0/20` | Hyper-V virtual network |
| `169.254.0.0/16` | Link-local addressing |

No persistent routes were listed.

**Analysis:**

The default route directs traffic for destinations without a more specific matching route towards `192.168.1.1`.

The route uses the Wi-Fi interface with source address `192.168.1.134`.

The routing table also contains routes associated with the virtual networking environments.

## 5.9 Gateway Connectivity

**Command:**

```powershell
Test-Connection -ComputerName 192.168.1.1 -Count 4
```

Two successful replies were displayed:

| Reply | Latency |
|---|---:|
| 1 | 2 ms |
| 2 | 9 ms |

This confirmed ICMP reachability to the default gateway. Only two successful replies were visible in the collected output.

## 5.10 External Connectivity

**Command:**

```powershell
Test-Connection -ComputerName 1.1.1.1 -Count 4
```

All four requests succeeded:

| Reply | Latency |
|---|---:|
| 1 | 4 ms |
| 2 | 6 ms |
| 3 | 4 ms |
| 4 | 8 ms |

This confirmed external IPv4 ICMP connectivity at the time of testing.

A successful ping does not guarantee that every Internet service or application is available.

## 5.11 Traceroute Analysis

**Command:**

```powershell
tracert -4 1.1.1.1
```

**Observed route:**

| Hop | Address classification | Interpretation |
|---|---|---|
| 1 | `192.168.1.1` | Home gateway |
| 2 | `10.0.29.76` | Private IPv4 address |
| 3 | `172.16.16.129` | Private IPv4 address |
| 4 | `10.220.123.84` | Private IPv4 address |
| 5 | `10.221.225.95` | Private IPv4 address |
| 6 | Public IPv4 address | Intermediate upstream hop |
| 7 | Public IPv4 address | Intermediate upstream hop |
| 8 | Public IPv4 address | Intermediate upstream hop |
| 9 | `1.1.1.1` | Destination |

The trace completed successfully in nine hops.

The intermediate public IP addresses have been omitted from this public documentation.

**Analysis:**

The first hop was the home gateway.

Several intermediate hops used private IPv4 address ranges, consistent with internal upstream network infrastructure.

The subsequent public IPv4 hops indicated progression through the upstream network towards the destination.

The final destination, `1.1.1.1`, was reached successfully.

Traceroute identifies responding Layer 3 hops. It does not reveal the complete physical network topology.

Differences in response times between hops do not necessarily indicate network congestion. Routers may prioritise or limit ICMP responses.

## 5.12 Troubleshooting Another Local Network Address

An additional investigation examined communication with another address on the local subnet.

**ICMP test:**

```powershell
Test-Connection -ComputerName 192.168.1.130 -Count 2
```

Both requests timed out.

**Neighbour table inspection:**

```powershell
Get-NetNeighbor -InterfaceAlias WiFi -AddressFamily IPv4 |
Format-Table IPAddress, LinkLayerAddress, State
```

The address `192.168.1.130` appeared in the neighbour table. Its state changed between Stale and Reachable during subsequent observations.

**TCP port 80 test:**

```powershell
Test-NetConnection -ComputerName 192.168.1.130 -Port 80 -InformationLevel Detailed
```

**Observed results:**

```text
RemoteAddress    : 192.168.1.130
RemotePort       : 80
InterfaceAlias   : WiFi
SourceAddress    : 192.168.1.134
NetRoute         : 0.0.0.0
PingSucceeded    : False
TcpTestSucceeded : False
```

**Analysis:**

The TCP connection to port 80 failed.

The route information indicated that the destination was directly reachable through the local interface rather than through the default gateway.

However, the unsuccessful ICMP and TCP tests do not establish that the device was offline.

Possible explanations include:

- The device was unavailable.
- ICMP requests were blocked.
- No service was listening on TCP port 80.
- A firewall was filtering connections.

The identity and configuration of the other device were not established. No further investigation was undertaken.

---

# 6. Technical Findings

The investigation established the following:

| Area | Finding |
|---|---|
| Active connection | Wi-Fi |
| Local IPv4 address | `192.168.1.134/24` |
| Default gateway | `192.168.1.1` |
| DHCP server | `192.168.1.1` |
| DNS configuration | Cloudflare and Google Public DNS |
| DNS resolution | Successful |
| Gateway connectivity | Successful replies observed |
| External IPv4 connectivity | Four successful ICMP replies |
| Traceroute | Nine responding hops |
| Routing | Default route through Wi-Fi |
| Local troubleshooting | TCP port 80 connection unsuccessful |

The investigation provided a practical view of how several networking services and protocols operate together.

# 7. Troubleshooting Principles Demonstrated

Several important troubleshooting principles emerged from this exercise:

**1. A disconnected interface is not necessarily a fault.**

The Ethernet interface was disconnected, but the computer maintained connectivity through Wi-Fi.

**2. A negotiated link speed is not actual throughput.**

The reported Wi-Fi link speed does not establish the real Internet transfer rate.

**3. DNS resolution and DNS caching are different observations.**

A successful DNS lookup may be answered from the local cache rather than by a new query to an external resolver.

**4. Neighbour states are dynamic.**

A Stale neighbour entry does not establish that a device is offline.

**5. A failed ping does not prove a device is offline.**

ICMP traffic can be blocked independently of other network communication.

**6. A failed TCP connection does not necessarily mean the destination is unreachable.**

A service may not be listening, or a firewall may prevent the connection.

**7. Traceroute does not reveal the physical network topology.**

It identifies responding Layer 3 hops along a network path.

# 8. Skills Demonstrated

- Windows PowerShell networking commands.
- Network adapter identification.
- IPv4 addressing and subnetting.
- DHCP configuration and lease inspection.
- DNS configuration and name resolution.
- ARP and IPv4 neighbour-table interpretation.
- Routing table interpretation.
- Interface metrics.
- ICMP connectivity testing.
- TCP connectivity testing.
- Traceroute analysis.
- Basic network troubleshooting.
- Technical documentation and evidence interpretation.

# 9. Project Limitations

This was a host-side investigation using Windows networking tools.

It did not include:

- Router or access point administration.
- Switch configuration.
- VLAN configuration or testing.
- Physical cable testing.
- Wireless spectrum analysis.
- Firewall rule inspection.
- ISP infrastructure verification.
- Network throughput benchmarking.

The findings describe the information observable from the Windows computer during the investigation. They do not establish the complete configuration or physical architecture of the home network.

Sensitive information, including the original Wi-Fi network name and MAC addresses, has been omitted from this public documentation.

# 10. Lessons Learned and Conclusion

This project connected networking theory with observable behaviour on a real home LAN.

It provided practical experience investigating IPv4 addressing, subnetting, DHCP, DNS, ARP, routing and connectivity.

It also demonstrated the importance of interpreting diagnostic results carefully rather than treating a failed test as definitive evidence of a network failure.

The investigation strengthened my understanding of how a Windows endpoint communicates across a local network and towards external destinations.

It provides a practical foundation for further CCNA exercises involving:

- Cisco router and switch configuration.
- VLAN creation and management.
- Trunking and inter-VLAN routing.
- Static and dynamic routing.
- Network segmentation.
- More advanced troubleshooting.

**Project status:** Completed

**Learning pathway:** Networking and CCNA Foundations
