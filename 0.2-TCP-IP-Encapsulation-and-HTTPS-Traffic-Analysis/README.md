# TCP/IP Encapsulation and HTTPS Traffic Analysis

## 1. Project Overview

A practical investigation of TCP/IP communication, network packet capture and the differences between HTTP and HTTPS, conducted from a Windows computer using PowerShell, Windows Packet Monitor (PktMon) and Wireshark/TShark.

The objective was to observe how application data travels through the TCP/IP networking layers, examine packet headers, understand encapsulation and investigate how HTTPS uses Transport Layer Security (TLS) to protect application data during transmission.

This project builds on the previous Home Network Architecture and LAN Case Study and forms part of my Networking and CCNA Foundations learning pathway.

The investigation combines foundational networking concepts with an introductory exploration of packet analysis and TLS.

## 2. Objectives

- Understand the basic principles of TCP/IP encapsulation and decapsulation.
- Identify the Ethernet, IPv4 and TCP headers within captured packets.
- Generate HTTP and HTTPS traffic from Windows PowerShell.
- Understand the differences between HTTP and HTTPS.
- Capture network traffic using Windows Packet Monitor.
- Convert ETL capture files into PCAPNG format.
- Use Wireshark/TShark to inspect captured network traffic.
- Identify HTTP requests and responses.
- Examine the TLS Client Hello and Server Hello messages.
- Identify the negotiated TLS version and cipher suite.
- Understand which information remains visible and which information is protected by encryption.
- Interpret packet capture results and document technical limitations.

## 3. Lab Environment

| Component | Details |
|---|---|
| Computer | Dell OptiPlex 9020 |
| Processor | Intel Core i7 |
| RAM | 16 GB |
| Operating system | Windows 11 build 22000 (21H2) |
| Terminal | PowerShell 7.7.0 |
| Active network connection | Wi-Fi |
| Wireless adapter | Realtek 8811CU Wireless LAN 802.11ac USB NIC |
| Packet capture utility | Windows Packet Monitor (PktMon) |
| Packet analysis software | Wireshark 4.6.10 / TShark |
| Packet capture format | ETL and PCAPNG |
| Destination used for HTTP/HTTPS testing | example.com |
| Destination IPv4 address | 104.20.23.154 |

The computer was connected through Wi-Fi during the investigation.

The source IPv4 address observed during the capture was:

`192.168.1.134`

The destination IPv4 address used for the HTTP and HTTPS comparison was:

`104.20.23.154`

The HTTP and HTTPS requests were generated against the same hostname and destination IP address, allowing a more direct comparison of the two communication methods.

## 4. Network Communication Overview

The logical communication path observed during the investigation:

```text
          Windows Computer
           192.168.1.134
                  |
               Wi-Fi
                  |
           Home Gateway
                  |
             Internet
                  |
          example.com
         104.20.23.154
```

The investigation examined two types of application communication:

**HTTP**

- TCP destination port 80.
- Application requests and responses transmitted without TLS encryption.
- HTTP request headers visible in the packet capture.

**HTTPS**

- TCP destination port 443.
- TLS negotiation performed before protected application communication.
- HTTP application data protected by TLS encryption.

Both communication types use TCP and IP in the captured exchanges.

## 5. Practical Investigation and Evidence

All investigations and packet-analysis commands were conducted through PowerShell.

Wireshark's graphical interface was not required for the main analysis. TShark, its command-line packet analysis utility, was used to inspect the PCAPNG capture.

The actual packet capture files were stored locally during the investigation.

Sensitive information, including MAC addresses, has been omitted from this public documentation where appropriate.

### 5.1 Environment and Tool Discovery

The initial investigation established the available operating system tools and network interfaces.

PowerShell commands used included:

```powershell
$PSVersionTable
Get-ComputerInfo
Get-Command curl.exe, pktmon.exe, tshark.exe -ErrorAction SilentlyContinue
Get-NetAdapter
Get-NetIPConfiguration
```

The investigation identified:

- PowerShell 7.7.0.
- Windows Packet Monitor available through `pktmon.exe`.
- `curl.exe` available for generating HTTP and HTTPS requests.
- Wi-Fi as the active network interface.
- Additional virtual network interfaces associated with Hyper-V and VirtualBox.
- Wireshark/TShark initially unavailable through the PowerShell command lookup.

Wireshark was subsequently installed or updated using Windows Package Manager.

The installation was verified using:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" --version
```

Observed version:

`TShark (Wireshark) 4.6.10`

TShark was installed in the standard Wireshark directory but was not available through the existing PowerShell PATH configuration.

Therefore, the full executable path was used in subsequent commands.

### 5.2 Initial HTTPS Connectivity Test

Command:

```powershell
curl.exe -v --http1.1 https://example.com/
```

Observed results:

- DNS resolution succeeded.
- TCP connection to destination port 443 succeeded.
- TLS negotiation completed.
- HTTP/1.1 was selected through ALPN.
- The server returned `HTTP/1.1 200 OK`.
- The HTML response body was received.

The output confirmed successful HTTPS communication.

The `-v` option provided additional connection and TLS information.

The `--http1.1` option ensured that HTTP/1.1 was used for the application-level exchange.

### 5.3 Initial HTTP Connectivity Test

Command:

```powershell
curl.exe -v --http1.1 http://example.com/
```

Observed results:

- TCP connection to destination port 80 succeeded.
- An HTTP GET request was transmitted.
- The server returned `HTTP/1.1 200 OK`.
- The response body was received.

The request was not protected by TLS.

This provided a useful comparison with the HTTPS request because both tests used the same hostname and destination IP address.

An earlier test against `neverssl.com` timed out when attempting to connect through TCP port 80.

This result was documented but not treated as evidence that HTTP traffic was universally blocked.

### 5.4 Network Connection Inspection

Command:

```powershell
Get-NetTCPConnection -RemotePort 443 -State Established
```

The command returned multiple established TCP connections using remote port 443.

The local IPv4 address was:

`192.168.1.134`

The connections used different remote IP addresses and local ephemeral ports.

This demonstrated that multiple TCP connections can exist simultaneously on the same computer.

The output was not treated as proof that every listed connection belonged to the curl.exe test, because other applications and background services were also active.

A TCP connection can be identified using its four-tuple:

| Parameter | Description |
|---|---|
| Source IP | Address of the local computer |
| Source port | Local TCP port |
| Destination IP | Address of the remote endpoint |
| Destination port | Remote TCP port |

### 5.5 Packet Monitor Configuration

A dedicated evidence directory was created:

`C:\Users\SmartAdmin\Lab02-Evidence`

The capture files were assigned the following paths:

```powershell
$Etl = "$HOME\Lab02-Evidence\Lab02-Capture.etl"
$Pcap = "$HOME\Lab02-Evidence\Lab02-Capture.pcapng"
```

The capture was started using:

```powershell
pktmon start --capture --pkt-size 0 --file-name $Etl
```

Important configuration details:

| Parameter | Configuration |
|---|---|
| Capture mode | Packet capture |
| Packet size | Full packet (`0`) |
| Monitored components | All |
| Packet filters | None |
| Logging mode | Circular |
| Maximum log size | 512 MB |

Using a packet size of zero requested full packet capture rather than limiting the captured packet length to the default 128 bytes.

The capture included all monitored components and had no specific packet filters configured.

Capture status was checked using:

```powershell
pktmon status
```

The output confirmed that packet capture was active.

No events lost were reported by the status output.

### 5.6 Generating HTTP and HTTPS Traffic During Capture

While PktMon was running, the following commands were executed.

HTTPS:

```powershell
curl.exe -v --http1.1 https://example.com/
```

HTTP:

```powershell
curl.exe -v --http1.1 http://example.com/
```

Both requests completed successfully.

Observed results:

| Parameter | HTTP | HTTPS |
|---|---|---|
| Destination hostname | example.com | example.com |
| Destination IPv4 | 104.20.23.154 | 104.20.23.154 |
| Destination TCP port | 80 | 443 |
| Application protocol | HTTP/1.1 | HTTP/1.1 |
| Server response | 200 OK | 200 OK |
| TLS encryption | No | Yes |

The two requests used the same destination IPv4 address.

This made the comparison particularly useful because the main difference was the application transport protection provided by TLS.

### 5.7 Stopping and Converting the Capture

After generating the HTTP and HTTPS traffic, the capture was stopped:

```powershell
pktmon stop
```

PktMon reported:

`No events lost`

The original ETL capture was then converted into PCAPNG format:

```powershell
pktmon etl2pcap $Etl --out $Pcap
```

Observed conversion results:

| Parameter | Result |
|---|---:|
| Packets total | 331,889 |
| Packet drop count | 121 |
| Packets formatted | 331,889 |

The conversion successfully created the PCAPNG file.

The two capture files were verified using:

```powershell
Get-ChildItem "$HOME\Lab02-Evidence" |
Select-Object Name, Length, LastWriteTime
```

Observed file sizes:

| File | Size |
|---|---:|
| Lab02-Capture.etl | 300,953,458 bytes |
| Lab02-Capture.pcapng | 378,111,396 bytes |

Both files were retained as original investigation evidence.

**Capture limitation:**

PktMon reported no events lost when the capture was stopped, while the subsequent conversion reported 121 packet drops.

A later `pktmon counters` command returned:

`All counters are zero.`

These observations were recorded separately.

The available evidence does not establish the precise cause of the 121 reported drops. Therefore, the capture should not be described as completely lossless.

### 5.8 Protocol Hierarchy Analysis

The PCAPNG file was examined using TShark.

Command:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r "$HOME\Lab02-Evidence\Lab02-Capture.pcapng" -q -z io,phs
```

The protocol hierarchy identified the following:

| Protocol | Observed packets |
|---|---:|
| Ethernet | 331,889 |
| IPv4 | 186,202 |
| TCP | 11,812 |
| UDP | 174,292 |
| TLS | 636 |
| QUIC | 3,226 |
| DNS over TCP | 4 |
| DNS over UDP | 126 |
| HTTP | 2 |
| ICMP | 72 |
| ARP | 42 |
| IPv6 | 7 |

The capture contained substantially more traffic than the two curl.exe requests.

This was expected because the capture monitored all components without filters. Other applications, background services and network processes also generated traffic.

The protocol hierarchy demonstrated that multiple networking protocols operate simultaneously on a computer.

It also provided an opportunity to distinguish between:

- Ethernet frames.
- IPv4 packets.
- TCP segments.
- UDP datagrams.
- Application protocols.

These terms describe different layers of network communication and should not be treated as interchangeable.

### 5.9 HTTP Request and Response Analysis

The HTTP traffic was isolated using the following TShark display filter:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r "$HOME\Lab02-Evidence\Lab02-Capture.pcapng" -Y "http" -T fields -e frame.number -e frame.time -e ip.src -e tcp.srcport -e ip.dst -e tcp.dstport -e http.request.method -e http.host -e http.request.uri -e http.response.code
```

Two relevant frames were identified:

| Frame | Source | Destination | Observation |
|---|---|---|---|
| 211056 | 192.168.1.134:55214 | 104.20.23.154:80 | HTTP GET request |
| 211095 | 104.20.23.154:80 | 192.168.1.134:55214 | HTTP 200 response |

The request contained:

```http
GET / HTTP/1.1
Host: example.com
User-Agent: curl/8.0.1
Accept: */*
```

This information was visible in the packet capture.

The HTTP request was transmitted without TLS protection.

### 5.10 Inspecting Ethernet, IPv4 and TCP Headers

The HTTP request frame was examined in greater detail.

Command:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r "$HOME\Lab02-Evidence\Lab02-Capture.pcapng" -Y "frame.number == 211056" -V
```

The packet contained the following protocol layers:

**Ethernet II**

- Source MAC address: local network interface.
- Destination MAC address: home gateway.
- EtherType: IPv4 (`0x0800`).

**IPv4**

| Field | Observed value |
|---|---|
| Source address | 192.168.1.134 |
| Destination address | 104.20.23.154 |
| Header length | 20 bytes |
| Total length | 114 bytes |
| TTL | 128 |
| Protocol | TCP (6) |

**TCP**

| Field | Observed value |
|---|---|
| Source port | 55214 |
| Destination port | 80 |
| Header length | 20 bytes |
| TCP payload | 74 bytes |
| Flags | PSH, ACK |

**HTTP**

The application payload contained the readable HTTP GET request.

This packet demonstrated how the application data was carried inside TCP, which was carried inside IPv4, which was carried inside an Ethernet frame.

The destination Ethernet MAC address belonged to the local gateway rather than the remote web server.

This is an important networking concept: when communicating with a destination outside the local subnet, the computer normally sends the Ethernet frame to the MAC address of its next-hop gateway.

The remote destination IP address remains the destination in the IPv4 header.

### 5.11 TLS Client Hello Analysis

The HTTPS connection was investigated by identifying the TLS Client Hello.

Command:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r "$HOME\Lab02-Evidence\Lab02-Capture.pcapng" -Y "tls.handshake.type == 1 && ip.addr == 104.20.23.154" -T fields -e frame.number -e frame.time -e ip.src -e tcp.srcport -e ip.dst -e tcp.dstport -e tls.handshake.extensions_server_name
```

Observed result:

| Parameter | Value |
|---|---|
| Frame | 151801 |
| Source | 192.168.1.134:55210 |
| Destination | 104.20.23.154:443 |
| TLS message | Client Hello |
| Server Name Indication | example.com |

The Client Hello was then inspected in detail.

Command:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r "$HOME\Lab02-Evidence\Lab02-Capture.pcapng" -Y "frame.number == 151801" -V
```

Important observations:

- The client advertised support for TLS 1.3, TLS 1.2, TLS 1.1 and TLS 1.0.
- The client advertised multiple cipher suites.
- The supported groups included X25519, secp256r1 and secp384r1.
- The Client Hello included the server name `example.com`.
- The client offered HTTP/1.1 through ALPN.
- An X25519 key share was included.

**Important distinction:**

The Client Hello shows what the client offers and supports.

It does not, by itself, establish which TLS version or cipher suite the server ultimately selects.

The negotiated values must be examined in the server's response.

### 5.12 TLS Server Hello Analysis

The corresponding Server Hello was identified in frame 151839.

Command:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r "$HOME\Lab02-Evidence\Lab02-Capture.pcapng" -Y "frame.number == 151839" -V
```

The Server Hello confirmed:

| Parameter | Observed value |
|---|---|
| Negotiated TLS version | TLS 1.3 |
| Cipher suite | TLS_AES_256_GCM_SHA384 |
| Cipher suite identifier | 0x1302 |
| Key exchange group | X25519 |
| Server Name | example.com |

The Server Hello included:

```text
Cipher Suite: TLS_AES_256_GCM_SHA384 (0x1302)

Supported Version: TLS 1.3 (0x0304)

Group: x25519 (29)
```

**An important observation about TLS version fields:**

Wireshark displayed a TLS 1.2 legacy version field in the Server Hello record.

However, the `supported_versions` extension explicitly identified TLS 1.3.

TLS 1.3 retains certain legacy version fields for compatibility. These fields must not be interpreted in isolation when determining the negotiated TLS version.

The `supported_versions` extension is the relevant evidence in this capture.

### 5.13 Inspecting TLS Records

The subsequent TLS records were examined using:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r "$HOME\Lab02-Evidence\Lab02-Capture.pcapng" -Y "tcp.stream == 16 && tls" -T fields -e frame.number -e tls.record.content_type -e tls.record.length -e _ws.col.Protocol
```

The output identified several frames associated with the HTTPS connection:

| Frame | Observation |
|---|---|
| 151801 | Client Hello |
| 151839 | Server Hello and Change Cipher Spec |
| 151840 | Additional TLS 1.3 record |
| 151867 | Additional TLS 1.3 records |
| 151879 | Additional TLS 1.3 record |
| 151917 | Additional TLS 1.3 records |
| 151918 | Additional TLS 1.3 record |
| 151945 | Additional TLS 1.3 record |

Some records did not expose a value in the `tls.record.content_type` field.

This is not evidence that the packets contained no data.

In TLS 1.3, the inner content type of protected records is encrypted. Wireshark may identify the outer TLS record without exposing its protected inner content type.

This illustrates an important difference between examining unencrypted HTTP traffic and protected HTTPS application traffic.

### 5.14 Comparing HTTP and HTTPS Encapsulation

The HTTP request and TLS Client Hello were compared directly.

Command:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r "$HOME\Lab02-Evidence\Lab02-Capture.pcapng" -Y "frame.number == 211056 || frame.number == 151801" -T fields -e frame.number -e frame.protocols -e eth.type -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e http.request.method -e http.host -e tls.handshake.type -e tls.handshake.extensions_server_name
```

Observed results:

| Parameter | HTTP | HTTPS |
|---|---|---|
| Frame | 211056 | 151801 |
| Protocol hierarchy | Ethernet / IPv4 / TCP / HTTP | Ethernet / IPv4 / TCP / TLS |
| IPv4 source | 192.168.1.134 | 192.168.1.134 |
| IPv4 destination | 104.20.23.154 | 104.20.23.154 |
| TCP source port | 55214 | 55210 |
| TCP destination port | 80 | 443 |
| Application information | HTTP GET | TLS Client Hello |
| Hostname visibility | HTTP Host header | TLS SNI |

The comparison demonstrated that both communication types used the same underlying network and transport protocols.

The main difference was the additional TLS security layer used by HTTPS.

**HTTP communication:**

```text
Ethernet
   |
  IPv4
   |
  TCP
   |
  HTTP
   |
Readable application data
```

**HTTPS communication:**

```text
Ethernet
   |
  IPv4
   |
  TCP
   |
  TLS
   |
Protected application data
```

This is a simplified representation of the captured protocol hierarchy.

The TLS Client Hello is part of the negotiation process and is not equivalent to an encrypted HTTP request.

### 5.15 Understanding What HTTPS Protects

The investigation demonstrated that HTTPS does not hide every aspect of a network connection.

Information that remained observable in the capture included:

- Source and destination IP addresses.
- TCP source and destination ports.
- Packet sizes.
- Communication timing.
- TLS handshake information.
- The hostname in the observed Server Name Indication field.

The HTTP request headers were readable in the HTTP capture.

In contrast, subsequent protected HTTPS application communication was not available as readable HTTP content in the capture.

TLS provides encryption and integrity protection for application communication, while also supporting authentication of the server through its certificate and the associated validation process.

This investigation focused on packet visibility and TLS negotiation rather than a complete examination of certificate validation.

### 5.16 Packet Capture Counter Investigation

A final check examined the PktMon counters:

```powershell
pktmon counters
```

Observed result:

`All counters are zero.`

This was considered alongside the earlier results:

| Operation | Reported result |
|---|---|
| PktMon stop | No events lost |
| ETL-to-PCAPNG conversion | 121 packet drops |
| Subsequent PktMon counters | All counters zero |

The investigation did not establish the precise reason for the discrepancy.

The results were retained as a technical limitation rather than assigning an unsupported explanation.

## 6. Technical Findings

The investigation established the following:

| Area | Finding |
|---|---|
| HTTP connectivity | Successful |
| HTTPS connectivity | Successful |
| HTTP destination port | TCP 80 |
| HTTPS destination port | TCP 443 |
| Packet capture | Successfully completed |
| Capture formats | ETL and PCAPNG |
| Captured frames | 331,889 |
| Protocol hierarchy | Ethernet, IPv4, TCP, UDP, TLS, HTTP and others |
| HTTP request | Identified and inspected |
| HTTP response | HTTP 200 OK |
| TLS Client Hello | Identified |
| TLS Server Hello | Identified |
| Negotiated TLS version | TLS 1.3 |
| Cipher suite | TLS_AES_256_GCM_SHA384 |
| Key exchange group | X25519 |
| Encrypted application traffic | Protected TLS records observed |
| Conversion discrepancy | 121 packet drops reported |

The investigation connected foundational TCP/IP concepts with observable network traffic.

It also provided an introduction to packet analysis and the role of TLS in protecting application communication.

## 7. Troubleshooting Principles Demonstrated

Several important principles emerged from this exercise:

**1. Successful application communication can be tested using command-line tools.**

The curl.exe utility provided a practical way to generate HTTP and HTTPS requests and inspect the resulting responses.

**2. A packet capture contains more than the traffic generated by one application.**

Because the capture monitored all components without filters, it included background network traffic as well as the two test requests.

**3. Packet headers contain useful networking information.**

Ethernet, IPv4 and TCP headers provide information about local addressing, destination addressing, ports and packet delivery.

**4. The destination MAC address is not necessarily the remote server's MAC address.**

When communicating outside the local network, the computer normally sends the Ethernet frame to its default gateway.

**5. HTTP and HTTPS are not interchangeable.**

HTTP transmits application data without TLS protection, while HTTPS uses TLS to protect application communication.

**6. The Client Hello does not establish the negotiated TLS version.**

The server's response must also be examined.

**7. TLS 1.3 retains legacy version fields.**

The supported_versions extension must be considered when interpreting the negotiated protocol version.

**8. Encryption does not make all network metadata invisible.**

IP addresses, ports, packet sizes and timing remain observable. Some handshake information may also be visible.

**9. Capture and conversion results should be interpreted separately.**

A successful conversion does not automatically establish that every captured packet was preserved.

## 8. Skills Demonstrated

- Windows PowerShell command-line operation.
- Network traffic generation using curl.exe.
- Basic HTTP and HTTPS connectivity testing.
- Windows Packet Monitor operation.
- ETL capture and PCAPNG conversion.
- Wireshark/TShark installation and verification.
- Packet capture analysis.
- Protocol hierarchy interpretation.
- Ethernet header inspection.
- IPv4 header inspection.
- TCP header and port interpretation.
- HTTP request and response analysis.
- Basic TCP/IP encapsulation concepts.
- TLS Client Hello and Server Hello inspection.
- Introductory TLS 1.3 analysis.
- Cipher suite identification.
- Interpretation of encrypted network traffic.
- Technical evidence collection and documentation.

## 9. Project Limitations

This was a host-side packet analysis investigation conducted from a Windows computer.

It did not include:

- Cisco router or switch configuration.
- VLAN configuration or testing.
- Inter-VLAN routing.
- Firewall rule analysis.
- Full TLS certificate-chain validation.
- Decryption of HTTPS application traffic.
- Detailed cryptographic analysis.
- Performance or throughput benchmarking.
- Comprehensive packet-loss investigation.
- Analysis of every network conversation in the capture.

The packet capture included background network traffic because no specific capture filters were configured.

The ETL and PCAPNG files were relatively large because the investigation captured full packets across all monitored components.

The reported conversion discrepancy of 121 packets was not independently resolved.

The findings describe the traffic and protocol information observable in the captured session. They should not be interpreted as a complete analysis of every network connection or every aspect of TLS security.

## 10. Lessons Learned and Conclusion

This project connected foundational networking theory with actual network traffic captured from a Windows computer.

It provided practical experience generating HTTP and HTTPS traffic, capturing packets and examining the different protocol layers involved in communication.

The HTTP investigation demonstrated how application requests and headers can be visible in an unencrypted packet capture.

The HTTPS investigation provided an introduction to TLS negotiation, including the Client Hello, Server Hello, negotiated TLS version, cipher suite and key exchange group.

One of the most important lessons was understanding that encryption protects application data without necessarily hiding all network metadata.

The project also reinforced the importance of interpreting packet captures carefully, distinguishing between observed evidence and assumptions, and documenting limitations honestly.

This exercise builds on the previous Home Network Architecture and LAN Case Study and provides a foundation for further networking and security investigations.

Future learning activities will build on these concepts through:

- TCP connection establishment and termination.
- TCP flags, sequence numbers and acknowledgements.
- TCP retransmissions and connection troubleshooting.
- DNS packet analysis.
- DHCP packet analysis.
- ICMP packet analysis.
- VLANs and network segmentation.
- Cisco router and switch configuration.
- More advanced network troubleshooting.

**Project status: Completed**

**Learning pathway: Networking and CCNA Foundations**
