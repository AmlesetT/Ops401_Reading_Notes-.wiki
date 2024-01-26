Welcome to the Ops401_Reading_Notes- wiki!

Topic: Read Class 14 (Intrusion Detection and Prevention Systems - IDS/IPS)

This topic matters because intrusion detection and prevention systems are often the first step or indicator in establishing a better solution to safeguard your computer system, network, and data.

The Pros and Cons of Network Intrusion Detection Systems:

(1) List 2 differences between firewalls and an IDS?
> An Intrusion Detection System (IDS) is used to help monitor, identify, and alert the user/system when an issue or threat has been found. Whereas a firewall is used to help identify and protect against a threat or issue that has been found. Additionally, an IDS can show specific content within a network packet, which firewalls typically do not. They operate on different layers of the OSI model, firewalls usually operate at layer 3 (network layer) or layer 4 (transport layer) compared to IDS which operates at layer 7 (application layer).

(2) Under what circumstances would you choose a network-based IDS over a host-based IDS?
> A network-based IDS would be more preferable over a host-based IDS under the circumstances of using different operating systems within a company, lower cost to establish, more sensitive to detecting attacks as it monitors in real-time, less resource intensive so less hardware needed, easier to implement, and logging of attacks can be helpful even after the attack has taken place. 

(3) Name 3 major drawbacks of a NIDS?
> Three major drawbacks of a NIDS include: they cannot stop or block an attack from occurring, they do not process encrypted packets, resource allocation due to frequent false positives and needing an experienced engineer to solve/actively watch for threats.


Source Title: The Pros and Cons of Network Intrusion Detection Systems
Source Link: https://www.rapid7.com/blog/post/2017/01/11/the-pros-cons-of-intrusion-detection-systems/

## Things I want to know more about
What are the ethical considerations for divining into specific content within a network packet when using an IDS?
Is a firewall equivalent to an (IDS + IPS)?