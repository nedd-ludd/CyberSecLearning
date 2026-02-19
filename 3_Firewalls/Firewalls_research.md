# 3. FIREWALLS

## What is a firewall?
A firewall is a network security control that enforces policy between trust boundaries. It monitors, inspects, and controls network traffic according to a defined policy set (rules), which are commonly presented in a table or rulebase.

Traditional firewalls primarily make decisions based on IP addresses, ports, and protocols. More modern firewalls are capable of inspecting the contents of traffic (after decryption where applicable) to identify applications, users, and known malicious patterns.

Firewalls often provide additional functionality beyond basic traffic filtering. Many can act as VPN endpoints or concentrators, encrypting and decrypting traffic for remote access or site-to-site connectivity. In enterprise environments, firewalls commonly operate as Layer 3 devices, performing routing and Network Address Translation (NAT) at network ingress and egress points. Some firewalls may also perform limited load-balancing functions.

## Intended Defence
Firewalls are designed to reduce attack surface and enforce least-privilege network access. Common protections include:

- Unauthorised access: Blocking traffic that is not explicitly permitted by policy.

- Port scanning and reconnaissance: Detecting or blocking attempts to identify open services.

- Exploitation of exposed services: Preventing known attacks using signature-based or behaviour-based inspection.

- Malicious outbound traffic: Blocking command-and-control or unauthorised application traffic (NGFWs).

- Brute-force attempts: Rate-limiting or blocking repeated login attempts against services such as VPNs, SSH, or RDP.

- Basic DoS mitigation: Handling small-scale denial-of-service attempts through rate limiting or traffic distribution.

- Firewalls are a preventive control and are not sufficient on their own to stop phishing, insider threats, or large-scale DDoS attacks.

### Trade-offs
Deploying and operating firewalls introduces several trade-offs:

- Cost: Hardware, licensing, support contracts, and operational overhead.

- Lifecycle integration: Ongoing patching, upgrades, and eventual replacement.

- Own weaknesses: Firewalls are systems with vulnerabilities (CVEs) and must be secured themselves.

- Complexity: Advanced features increase configuration and operational difficulty.

- Increased attack surface: Management interfaces, APIs, and VPN services introduce risk.

- Security-induced complexity: More controls can increase the chance of misconfiguration.

- Control fatigue / tool sprawl: Excessive or poorly integrated security tooling reduces effectiveness.

## Types

Firewalls come in various flavours depending on application, scale, level of protection and integration, and several other factors. A list of the most common types or contrasts are listed below:

- **Physical / Virtual**: 
  - A physical firewall is a selfcontained stand-alone dedicated unit, purpose built.
  - A virtual firewall usually takes the form of firewall software operating on a general purpose computing machine or instance either on private or public cloud.
- **Traditional or NGFW**:
  - Traditional firewalls mainly operate at Layer 3 & 4 using IPs Ports and Protocols to forwarding decisions.
  - Next-Generation Firewalls (NGFWs) extend inspection to Layer 7, enabling application awareness, IPS, and user-based policies.

  Sometimes a NGFW can be called:
  - Application layer gateway
  - Stateful multilayer inspection
  - Deep packet inspection
- **Proxy firewall**: An early device acting as a gateway between usually networked devices, it commonly performed content caching but impacted throughput.
- **Web Application Firewall (WAF)**: Is specifically optimised for web traffic and applications and understands HTTP/HTTPS semantics, not just IPs, ports, and protocols.
- **Unified Threat Monitoring (UTM)**: A term for an older generation firewall combining multiple functions. Using all of these functions often reduced throughput. Newer NGFWs offer multi functionality like UTMs but are marketed differently and have had improvements to throughput. 

- **Domestic Consumer Routers**: These typically provide basic stateful packet inspection, limited configurability, and reduced performance compared to enterprise firewalls.

### Brands / Products
There is a wide range of firewall vendors, each with different strengths, costs, and use cases. Common enterprise brands include:

- Palo Alto
- Fortinet
- Cisco
- Checkpoints
- Sophos
- Juniper

Products differ in performance, inspection depth, management complexity, and licensing models.

### Specs
Firewall capability is typically specified using the following metrics:
- Throughput: Maximum traffic processed (Mbps or Gbps)
  - Raw firewalling
  - Threat prevention / IPS enabled
  - SSL/TLS inspection enabled

- Concurrent sessions: Total number of simultaneous connections supported.
- New connections per second (CPS): Rate at which sessions can be established.
- VPN throughput: Encrypted traffic performance (Mbps or Gbps).
- Interfaces / ports: Number and speed of network interfaces (1G, 10G, 40G, etc.).
- Real-world throughput is always lower once inspection and logging features are enabled.

## Application of rules
Most firewalls will start evaluating at the top of the rule base and work down until a match is found, this means:

- *Specific* rules are placed at the top, above general rules.
- Broad allow rules near the top increase risk.
- An **Implicit Deny** rule usually exists at the bottom.

Firewall policies (often called Access Control Lists or ACLs) may include:
- Rule number or name
- Source IP or zone
- Destination IP or zone
- Port and protocol
- Application
- Time of day
- Action (allow, deny, log)

### Intrusion Prevention System (IPS)

IPS functionality is commonly integrated into NGFWs. It inspects traffic for known attack signatures or anomalous behaviour and can block traffic inline.
- Signature-based detection matches known attack patterns.
- Anomaly-based detection identifies deviations from normal behaviour.

IPS systems contain thousands of signatures and must be tuned to reduce false positives.

## Example workflow for Junior

- Access firewall via web interface or SSH (role-based access).
- Review logs and alerts.
- Check rule changes and configuration drift.
- Assist with rule requests and documentation.
- Escalate suspicious activity to senior staff.

## Essential Skills
- Networking fundamentals and OSI model
- IP addressing and subnetting
- Understanding of TCP/UDP and common protocols
- Log analysis
- Attention to detail
- Knowledge of common ports
- Basic scripting and automation

## Common Port numbers

- 20/21 – FTP
- 22 – SSH
- 53 – DNS
- 80 – HTTP
- 443 – HTTPS
- 3389 – RDP
- 445 – SMB

Different configs for different set up examples

## Essential parts of a firewall
- Data plane (traffic forwarding)
- Control plane (routing and session control)
- Management plane (administration interface)
- Rule engine
- Logging and monitoring
- Update and signature services

## Terms and acronyms
- NGFW – Next-Generation Firewall
- OSI – Open Systems Interconnection model
- UTM – Unified Threat Management
- IDS / IPS – Intrusion Detection / Prevention System
- ASIC – Application-Specific Integrated Circuit
- NPU – Network Processing Unit
- TCP / UDP – Transmission Control Protocol / User Datagram Protocol
- TLS / SSL – Transport Layer Security, Secure Sockets Layer (Encryption protocols) 
- VPN – Virtual Private Network
- CSU / DSU - Channel Service Unit/Data Service Unit
- WAF – Web Application Firewall
- NTP - Network Time Protocol
- ICMP - Internet Control Message Protocol (PING)



## CompTIA Security+ Sections
#### 2.5 Explain the purpose of mitigation techniques used to secure the enterprise

- Segmentation
- Access control
  - Access control list (ACL)
- Monitoring
- Hardening techniques
  - Host-based firewall

---

#### 3.2 Given a scenario, apply security principles to secure enterprise infrastructure

- Firewall types
  - Web application firewall (WAF)
  - Unified threat management (UTM)
  - Next-generation firewall (NGFW)
  - Layer 4 / Layer 7

---

#### 4.5 Given a scenario, modify enterprise capabilities to enhance security

- Firewall
  - Rules
  - Access lists
  - Ports/protocols
  - Screened subnets

---

#### 4.9 Given a scenario, use data sources to support an investigation

- Log data
  - Firewall logs


## Simulation Environemnts

- Vendor free labs
- Virtual firewall home labs
- Rule-writing exercises
- Log analysis scenarios
## Project Ideas
- Get a firewall and config it
- Reading the docs of a firewall, trying to understand


## References & Links
- Professor Messer 4.5 https://www.youtube.com/watch?v=VgNyh4HEqSU
- CISCO - https://www.cisco.com/site/uk/en/learn/topics/security/what-is-a-firewall.html