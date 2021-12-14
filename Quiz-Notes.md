Logging Slides
[Module 02 - Logging](https://docs.google.com/presentation/d/1RZMRmS3_IlVioRkjL_4tYLk7X4vxDrYkoEvMzOvAIqw/edit#slide=id.p14)
[Vyos Logging](https://docs.vyos.io/en/latest/configuration/system/syslog.html)

Seg slides
[Segmentation](https://docs.google.com/presentation/d/1hqENHDRTEY8_gco3WucqbtA0aQdQYlDdTMQSgvRCxPM/edit#slide=id.p3)

DNS slides
[DNS](https://docs.google.com/presentation/d/1-MusfyNrPQT5wPy9FPW74o7xwy4_bU6zY2PTJlxxCYA/edit#slide=id.g61f9f946ce_0_5)

VPN slides
[VPN Notes](https://docs.google.com/presentation/d/18hOk0hBF1Klslu2mBJ5olleOogXZvzqRFuoJ_jkSsU8/edit#slide=id.p4)

***
- Logging can be a form of accountability that shows who did what and when they did it
compliance in
  - Compliance
  - Investigations
  - Operations and Maintenance

### Logging Requirements 
- Analyze the sizing requirements.
  - What is the anticipated volume of logs and how will that grow in the out years.
  - What is the impact of this volume on the network
  - Where will the logs be stored and how much space?
  - Compression?
  - Copies?
  - Rotation/Destruction/Decay requirements
- Staffing and Budget
  - Who will analyze these logs, and what tools will they have at their disposal?
  - Cost, Schedule and Functionality 
    - A 24x7 SOC is expensive

### Log Management Task
- Are all sources producing logs? Are they making it from source to storage?
- Is the rotation scheme working?
- Time, is it synchronized?
- Do all log sources have an analytic task associated with them?
- Log reduction scheme
- Log Normalization


### Log Chalanges/approches 
- Timestamps and Time Accuracy
  - Use NTP and log in UTC format across the board.
  - Validate time sync periodically
  - Use an accurate clock
- Format and Correlation
  - Logs between data sources are inconsistent.  Is the source ip address in a particular field or is it called something like srcip, attacker ip, srcaddr or IP.
  - Normalization is needed to allow a correlated analysis across multiple log sources.

***
squid is a high-performance proxy caching server for web clients, supporting FTP, gopher, and HTTP data objects. Unlike traditional caching software, squid handles all requests in a single, non-blocking, I/O-driven process.

Install squid onto this machine using the following commands:

```
sudo yum install squid -y
systemctl start squid.service
systemctl enable squid
firewall-cmd --add-service=squid --permanent
firewall--cmd --reload
```

- Edit /etc/rsyslog.d/sec350.conf to contain:
```
user.notice @172.16.200.10
authpriv.* @172.16.200.10
local7.info @172.16.200.10
```
then systemctl restart rsyslog This will enable proxy01 to show up on log01's /var/log/remote-syslog directory

Configure browser for squid
- In System Settings, go to Network and Internet, then to Proxy, and set the proxy address to 172.16.50.4 and the port to 3128

***

## VPN
- Extend your intranet across the Internet
- Can encapsulate the entire packet, or just the data/payload
- Uses
  - Corporate email
  - Authentication
  - Web
  - Distributed File Systems and Shares
  - Network Resources

### Use Cases
- Site-to-Site
- Host-to-Host
- Remote Access – Road Warrior (This week's lab)

IPSEC Layer 3
- IP SECurity
  - Operates at what Layer?
- Authenticates and/or encrypts each IP Packet
- Security Architecture
  - Encapsulating Security Protocol (ESP)
    - Provides C+I+A and Authentication of entire IP Packet
  - Authentication Header (AH)
    - Provides Integrity and Authentication … Not Payload Encryption

***

## Applocker
- Allows you to Whitelist and/or Blacklist what applications could user(s) and group(s) run based on unique file identities 
  - AppLocker Rules
- Helps mitigate against using unknown applications in your environment
- Helps achieve security and compliance requirements

Applocker slides
[AppLocker](https://docs.google.com/presentation/d/1yHLIXBzHhakegHg3xRWRRnuOifpTKHeLp6vLJrXoehE/edit#slide=id.g55a1bb80c1_0_57)

***
Network firewalls slides
[Network Firewalls](https://docs.google.com/presentation/d/1Ei9jCTMsIIRiD3HiOlfWUJllbY92QHBdMSV-rzqV_bQ/edit#slide=id.g1b0f0b313a_0_2)

## Zone Policy
In zone-based policy, interfaces are assigned to zones, and inspection policy is applied to traffic moving between the zones and acted on according to firewall rules. A Zone is a group of interfaces that have similar functions or features. It establishes the security borders of a network. A zone defines a boundary where traffic is subjected to policy restrictions as it crosses to another region of a network.

Key Points:

-  A zone must be configured before an interface is assigned to it and an interface can be assigned to only a single zone.
-  All traffic to and from an interface within a zone is permitted.
-  All traffic between zones is affected by existing policies
-  Traffic cannot flow between zone member interface and any interface that is not a zone member.
-  You need 2 separate firewalls to define traffic: one for each direction.

Do you have an idea about stateless and statefull firewalls?
Stateful firewalls are capable of monitoring and detecting states of all traffic on a network to track and defend based on traffic patterns and flows. Stateless firewalls, however, only focus on individual packets, using preset rules to filter traffic.

What is a stateful firewall?
Stateful firewalls monitor all aspects of the traffic streams, their characteristics and communication channels. These firewalls can integrate encryption or tunnels, identify TCP connection stages, packet state and other key status updates.

What is a stateless firewall?
Stateless firewalls use clues from the destination address, source and other key values to assess whether threats are present, then block or restrict those deemed untrusted. Preset rules enforce whether traffic is permitted or denied, but the system is typically unable to determine the difference between truly desired communications and sophisticated attempts to disguise unauthorized communications as trusted ones. As one of the earlier iterations of firewalls, stateless firewalls don't look beyond the header of packet contents to determine if traffic is authorized.

Pros and Cons of Stateful vs. Stateless Firewalls
As with most compare and contrast scenarios, stateful and stateless firewalls each have their own strengths and weaknesses. Here are the pros and cons of stateless firewall vs. stateful firewall options.

***
proxy server slides
[Proxy Server](https://docs.google.com/presentation/d/1aUoiesvr2hsNDE0h5H5UzdGAs2F9y3Mz0K2XfOlVkmA/edit#slide=id.g61cfcf2015_0_127)
A server (computer system / application) that acts as an intermediary for requests from clients seeking resources from other servers. A client connects to the proxy server, requesting some service, such as a file, connection, web page, or other resource available from a different server and the proxy server evaluates the request as a way to simplify and control its complexity. (Wikipedia)

Network based
Forward proxy
Reverse proxy

Application based
Anonymizer: TOR, i2P, BurpSuite, etc

***
pki slides
[PKI](https://docs.google.com/presentation/d/1CZCboJGW4wsOhB-BaD_oK9xDswUJFFmefRj0Ju9E_a0/edit#slide=id.p4)

Purpose
What is a CA?
-  Binds a public key to an identity (person, server) with a certificate CA, RA, VA

## PKI 
-  the client generates a public-private key pair. The public key and information to be imprinted on the certificate are sent to the CA. The CA then creates a digital certificate consisting of the user's public key and certificate attributes. The certificate is signed by the CA with its private key.

How does one compromise a Public Key Infrastructure?
- Diginotar
- Commodo
- Sony
- Stuxnet
- GovRat
-  If a threat actor can sign their malware with a trusted vendor’s private key, then they dramatically increase the chance their malware will persist.

PKI Protection
- 2 party integrity (for protection of passphrase)
- Paranoid level of network isolation
- Consider offline where CSR’s come in, and Signed Certs go out on removable media
- Outsource it altogether

## Zeek
what is zeek
- Foramal Bro is a passive, open-source network traffic analyzer. It is primarily a security monitor that inspects all traffic on a link in depth for signs of suspicious activity.

- 1st line of code started in 1995 at Lawrence Berkeley National Laboratory (LBNL) with support of DoE.

- NSM
- Intrusion Detection
- Network Investigations
- Developing Solutions
- Research

- By default, when Zeek sees network traffic using an application protocol it knows about, it will log the details of those transactions to a file with a .log extension

- Gives you a mechanism to create custom logic for processing the transactions in the traffic it is examining

- Treats the actions taken by a protocol as a series of events, for which you can register event handlers written in Zeek code

### Config
- $PREFIX/etc/node.cfg
  - Monitoring Interface

- $PREFIX/etc/networks.cfg
   - Configure the monitored environment

- $PREFIX/etc/zeekctl.cfg
  - Configure the email address to receive messages and a desired log archival frequency

- Use ZeekControl

# zeekctl
[ZeekControl] > install
[ZeekControl] > start

# Zeek logs
- Generated and stored logs will be found under
  - $PREFIX/logs/current

- Weird.log
  - Unusual/exceptional activity that can indicate malformed connections, traffic that doesn’t conform to a particular protocol
    - Context is your judge!

- Notice.log
  - Identifies specific activity that Zeek recognizes as potentially interesting, odd, or bad.

zeek slides
[Zeek](https://docs.google.com/presentation/d/1KFcQGgWAd9afWtYDDHjAf467sWTo4gM0xGThhAiv3l4/edit#slide=id.p15)

IDS slides
[Intrusion Detection& Snort Notes](https://docs.google.com/presentation/d/1sQAYLJCwnBDy_9rh0DfC1jxfckXzWi9HOY3sz8U_yuk/edit#slide=id.g10686f4aa2f_2_141)


## IDS and Snort

- An intrusion detection system (IDS) analyzes traﬃc patterns and reacts to anomalous patterns by sending out alerts.

- Note that an IDS is inherently reactive; the attack has already begun when the IDS alerts.

### ids vrs ips
host>internet>firewall>ips>LAN
host>internet>firewall>edge router+IDS>LAN

### IDS detect
- Anomaly detection: Activity that deviates from the normal behavior

- Misuse detection: Execution of code that results in break-ins

- Specification based detection: Activity involving privileged software that is inconsistent with respect to a policy/specification

### types of IDS
-   Host Based IDS
  -   Installed locally on machines
  -   Monitoring local user activity
  -   Monitoring execution of system programs
  -   Monitoring local system logs
-   Network IDS (NIDS)
  -   Sensors are installed at strategic locations on the network
  -   Monitor changes in traffic pattern/ connection requests
  -   Monitor Users' network activity -- Deep Packet inspection
-   In this lab we're discussing NIDS

### Types of NIDS
- Signature Based IDS
  - Compares incoming packets with known signatures
  - E.g. Snort, Zeek/Bro, Suricata, etc.

- Anomaly Detection Systems
  - Learns the normal behavior of the system
  - Generates alerts on packets that are different from the normal behavior 

### Signature based NIDS
- Current Standard is Signature Based Systems

- Problems:
  - “Zero-day” attacks
  - Polymorphic attacks
  - Botnets – Inexpensive re-usable IP addresses for attackers

### Intrusion Detection Errors
- There are two types of errors when considering any intrusion detection system.
  - False negatives: a genuine attack is not detected. 
  - False positives: harmless behavior is misclassiﬁed as an attack.

- Which do think is a bigger problem?
  - An intrusion detection system is:
  - accurate: if it detects all genuine attacks;
  - precise: if it never reports legitimate behavior as an attack.

- It is easy to make an IDS that is either accurate or precise! Why? 
- It’s hard to do both simultaneously.

### Lessons
- False negatives and false positives are both bad for an IDS.
- An IDS must be very accurate or suﬀer from the base rate fallacy.
- An IDS with too many errors becomes useless.


Current Signature based systems – Fail to identify zero-day, polymorphic attacks.
IP Blacklists do not work.
Current AD sensor – High FPR
Elaborate on high FPR. The current state of the art. FPR and how does this prevent deployment in production systems.
Elaborate on Labeling training data.

snort slides
[Intrusion Detection + snort](https://docs.google.com/presentation/d/1bz6FeURjmKK08u6ylaYlmeegESkY0f2H-WO5Jsrmwe0/edit#slide=id.g10686f4aa2f_2_257)

***
