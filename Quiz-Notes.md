[Module 02 - Logging](https://docs.google.com/presentation/d/1RZMRmS3_IlVioRkjL_4tYLk7X4vxDrYkoEvMzOvAIqw/edit#slide=id.p14)
[Segmentation](https://docs.google.com/presentation/d/1hqENHDRTEY8_gco3WucqbtA0aQdQYlDdTMQSgvRCxPM/edit#slide=id.p3)

***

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

[Proxy Server](https://docs.google.com/presentation/d/1aUoiesvr2hsNDE0h5H5UzdGAs2F9y3Mz0K2XfOlVkmA/edit#slide=id.g61cfcf2015_0_127)
A server (computer system / application) that acts as an intermediary for requests from clients seeking resources from other servers. A client connects to the proxy server, requesting some service, such as a file, connection, web page, or other resource available from a different server and the proxy server evaluates the request as a way to simplify and control its complexity. (Wikipedia)

Network based
Forward proxy
Reverse proxy

Application based
Anonymizer: TOR, i2P, BurpSuite, etc

***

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



[Intrusion Detection& Snort Notes](https://docs.google.com/presentation/d/1sQAYLJCwnBDy_9rh0DfC1jxfckXzWi9HOY3sz8U_yuk/edit#slide=id.g10686f4aa2f_2_141)