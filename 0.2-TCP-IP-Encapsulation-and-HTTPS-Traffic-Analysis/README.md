# Lab 0.2 — TCP/IP Encapsulation and HTTPS Traffic Analysis

**Learning Pathway:** Networking and CCNA Foundations  
**Project Status:** Completed  
**Date:** 9 December 2026  
**Environment:** Windows, PowerShell 7.7.0, Wireshark / TShark 4.6.10, Npcap 1.83

---

## 1. Project Overview

This practical lab investigates how network communication is encapsulated across the TCP/IP model and how HTTP and HTTPS traffic can be examined using packet analysis tools.

Using PowerShell, Packet Monitor (PktMon) and TShark, I generated HTTP and HTTPS requests, captured network traffic and examined selected packets.

The investigation focused on identifying protocol layers, examining TCP connections, comparing HTTP with HTTPS and observing elements of the TLS 1.3 handshake.

The objective was to connect theoretical networking concepts with observable network traffic.

## 2. Learning Objectives

- Understand the relationship between the TCP/IP model and packet encapsulation.
- Identify Ethernet, IPv4, TCP, HTTP and TLS information in captured traffic.
- Generate HTTP and HTTPS requests using `curl.exe`.
- Capture network traffic using Windows Packet Monitor.
- Convert packet captures into PCAPNG format.
- Examine captured traffic using TShark.
- Compare the visibility of HTTP and HTTPS traffic.
- Recognise the limitations of packet captures and distinguish observations from assumptions.

## 3. Lab Environment

| Component | Description |
|---|---|
| Operating system | Windows |
| Shell | PowerShell 7.7.0 |
| Packet capture | Windows Packet Monitor (PktMon) |
| Packet analysis | Wireshark / TShark 4.6.10 |
| Packet capture driver | Npcap 1.83 |
| HTTP client | curl.exe |
| Network connection | Wi-Fi |
| Test hostname | example.com |

The investigation used an existing home network connection. Local network identifiers and personal system details have been omitted from this public documentation.

## 4. Practical Investigation and Evidence

### 4.1 Tool and environment verification

I first checked that the required Windows networking tools were available.

```powershell
$PSVersionTable.PSVersion

Get-Command curl.exe, pktmon.exe
```

TShark was also verified using its installation path:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" --version
```

**Observed results:**

- PowerShell 7.7.0 was available.
- `curl.exe` and `pktmon.exe` were accessible.
- TShark 4.6.10 was installed and operational.
- Npcap 1.83 was installed.

### 4.2 Generating HTTP and HTTPS traffic

I used `curl.exe` to generate requests to the same hostname.

HTTPS test:

```powershell
curl.exe -v --http1.1 https://example.com/
```

HTTP test:

```powershell
curl.exe -v --http1.1 http://example.com/
```

**Observed results:**

| Test | Destination port | Result |
|---|---:|---|
| HTTP | TCP 80 | HTTP/1.1 200 OK |
| HTTPS | TCP 443 | HTTP/1.1 200 OK |

Both requests succeeded during the packet capture.

An earlier attempt to access `neverssl.com` over HTTP timed out. This was recorded as an unsuccessful connection attempt, not evidence that HTTP traffic was universally blocked.

### 4.3 Capturing network traffic

I used PktMon to capture network packets while generating the HTTP and HTTPS requests.

```powershell
$Etl = "$env:USERPROFILE\Lab02-Evidence\Lab02-Capture.etl"

pktmon start --capture --pkt-size 0 --file-name $Etl
```

After generating the test traffic, I stopped the capture:

```powershell
pktmon stop
```

The capture was then converted into PCAPNG format:

```powershell
$Pcap = "$env:USERPROFILE\Lab02-Evidence\Lab02-Capture.pcapng"

pktmon etl2pcap $Etl --out $Pcap
```

**Observed results:**

- The capture contained 331,889 packets.
- PktMon reported no events lost when stopping the capture.
- The conversion process reported 121 packet drops.

The discrepancy between these results could not be explained conclusively during this investigation.

### 4.4 Examining the captured protocols

I used TShark to examine the protocol hierarchy:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r $Pcap -q -z io,phs
```

The capture contained several protocols, including:

| Protocol | Observed packets |
|---|---:|
| Ethernet | 331,889 |
| IPv4 | 186,202 |
| TCP | 11,812 |
| UDP | 174,292 |
| TLS | 636 |
| HTTP | 2 |
| ARP | 42 |
| IPv6 | 7 |

The capture included substantial background network traffic because it was not restricted to the two test connections.

These figures describe the captured traffic as classified by TShark, not just the HTTP and HTTPS tests.

### 4.5 Examining HTTP traffic

I filtered the capture to identify HTTP requests:

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -r $Pcap -Y http -T fields -e frame.number -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e http.request.method -e http.host -e http.response.code
```

**Observed results:**

- An HTTP GET request to `example.com` was identified.
- The destination TCP port was 80.
- The corresponding server response returned HTTP status code 200.

The HTTP request was readable in the packet capture, including its request method and hostname.

This demonstrated that ordinary HTTP application-layer information can be visible when traffic is captured without encryption.

### 4.6 Examining HTTPS and TLS 1.3

I examined the TLS handshake associated with the HTTPS connection.

The ClientHello contained:

- Server Name Indication (SNI): `example.com`.
- Supported TLS versions, including TLS 1.3.
- Supported cipher suites.
- Supported elliptic-curve groups.
- An X25519 key share.
- Application-Layer Protocol Negotiation (ALPN): `http/1.1`.

The ServerHello identified:

- Negotiated TLS version: TLS 1.3.
- Cipher suite: `TLS_AES_256_GCM_SHA384`.
- Key exchange group: X25519.

The ClientHello showed which versions the client supported. The ServerHello provided evidence of the selected TLS 1.3 version.

Some legacy version fields remain visible in TLS 1.3 handshake structures. These should not be confused with the negotiated protocol version.

### 4.7 Comparing HTTP and HTTPS

The captured HTTP and HTTPS packets demonstrated the following differences:

| Feature | HTTP | HTTPS |
|---|---|---|
| TCP destination port | 80 | 443 |
| Application protocol | HTTP | HTTP protected by TLS |
| Request contents | Readable | Encrypted after TLS establishment |
| Hostname visibility | HTTP Host header | SNI visible in this capture |
| TCP/IP information | Visible | Visible |

HTTPS protects application data through encryption, but it does not hide every aspect of network communication.

IP addresses, transport ports, packet sizes, timing and some TLS handshake information can remain observable.

## 5. Technical Findings

The investigation demonstrated several important networking concepts:

**Encapsulation:** Network communication can be examined through the Ethernet, IP, TCP and application-layer protocol information contained in captured packets.

**Transport layer:** Both HTTP and HTTPS used TCP in this investigation, with destination ports 80 and 443 respectively.

**HTTP visibility:** The HTTP GET request and its application-layer information were readable in the packet capture.

**HTTPS encryption:** The TLS handshake exposed some connection metadata, while the protected application data was not readable as ordinary HTTP content.

**TLS negotiation:** The ServerHello confirmed TLS 1.3 negotiation using the `TLS_AES_256_GCM_SHA384` cipher suite.

**Packet analysis:** TShark allowed the capture to be filtered and examined without manually inspecting every packet.

## 6. Troubleshooting and Limitations

Several limitations were identified:

- An initial HTTP connection attempt to another hostname timed out. The cause was not established.
- The capture included background network traffic unrelated to the test requests.
- PktMon reported no events lost, but the conversion process reported 121 packet drops. Their cause remains unresolved.
- The investigation examined selected packets and protocol information rather than every captured packet.
- The TLS analysis identified handshake information but did not decrypt HTTPS application data.

These limitations are important because packet captures provide evidence of observed network behaviour, not necessarily a complete explanation of every event.

## 7. Skills Demonstrated

- PowerShell-based network investigation.
- Basic use of Windows Packet Monitor.
- Packet capture conversion and inspection.
- Basic TShark filtering and protocol analysis.
- Identification of Ethernet, IPv4, TCP, HTTP and TLS information.
- Understanding of TCP/IP encapsulation.
- Comparison of HTTP and HTTPS.
- Introduction to TLS 1.3 handshake analysis.
- Evidence-based technical documentation.
- Recognition of investigation limitations.

## 8. Lessons Learned and Conclusion

This lab helped connect networking theory with practical packet-level observations.

By generating HTTP and HTTPS requests and examining the resulting traffic, I was able to identify how protocols are represented within captured packets and how encryption changes the visibility of application-layer information.

The investigation also reinforced the importance of using packet analysis tools carefully, documenting actual observations and acknowledging unresolved discrepancies rather than making unsupported conclusions.

This was an introductory practical investigation, providing a foundation for further study of TCP/IP networking, transport protocols, packet analysis and network security.

---

**Evidence and data handling:** The original ETL and PCAPNG captures are retained locally. They are not included in this public repository because of their large file sizes. The commands, selected observations and technical findings documented above provide the supporting evidence for this lab.
