# TOOL USED HERE

### ETTERCAP

Ettercap is a comprehensive, open-source network security tool used for analyzing, monitoring, and manipulating network traffic in a computer network. Originally developed for Unix-like operating systems, it has since been adapted for Windows as well. Ettercap operates as a man-in-the-middle (MITM) attack tool, allowing cybersecurity professionals, penetration testers, and ethical hackers to inspect and modify data as it passes through a network.

### Familiarization with tool
![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/01e5416a-d078-487c-a6b1-e09cbb5446b4)

So here we set the interface on which have to start sniffing and related attacks. Then we start sniffing on the interface.

### ARP Cache Poisoning

ARP spoofing is the process of linking an attacker’s MAC address with the IP address of a legitimate user on a local area network using fake ARP messages. As a result, data sent by the user to the host IP address is instead transmitted to the attacker.

### CAUSE OF ATTACK
The main cause of ARP spoofing attacks is the fundamental trust issue within the Address Resolution Protocol (ARP) itself. ARP is a network communication protocol that helps devices translate IP addresses, which are easy for humans to remember, into MAC addresses, which are the unique identifiers used by network devices.

### PREVENTION
We can prevent it by implementing the IDS(Intrusion detection system). Using the Arp-spoof detecting software.

### PERFORMING THE ATTACK
First we discover all the hosts and choose the target on which we want to perform ARP spoofing attack.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/787f77ce-dbdc-45a7-8f3c-446369496025)

To find the Victim gateway.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/edf378af-54d3-4cf4-87c6-a584bffb4322)

So here the target is 192.168.21.128 and the target gateway is 192.168.21.2

Then we perform the ARP poisoning attack

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/60a28e12-c9d7-409c-a134-2ceb87b60de5)

Now we can see that we are able to see the traffic. So our attack is successful.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/f454251a-9d64-4df8-b920-778f71101785)

When analyze the Splunk reports we can see that http request was successful but there was no sign of showing ARP spoof.

## Perform Denial of Service (DoS) attacks using ARP Cache Poisoning attacks.
The DoS (Denial of Service) attack plugin in ettercap is used to overload a target system or network with traffic in order to prevent the system or network from operating normally. This attack aims to prevent authorised users from accessing the target system or network. The way the DoS attack plugin in ettercap operates is by flooding the target with a lot of network traffic. Requests sent over the network, such as HTTP or DNS inquiries, might be considered genuine traffic.

As like the previous steps,

Scan for hosts

Add hosts as target (only the target ip & not the gateway ip)

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/7f56ffc4-2e95-435c-96d2-b80e6ef6c9f2)

Start arp poisoning the victim.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/50d13bac-9494-4e55-9339-915b5584626b)

And now run the dos_attack plugin.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/ddb5c678-8c46-4494-becd-ec49719a109e)

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/a73faac9-9230-4330-9c71-5a6a0d18d7b4)

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/694dbd9f-07e7-4633-ad80-ed3763253271)

IN victim Machine.

The victim becomes sluggish as soon as we enable the plugin since the target IP starts sending the victim a large number of packets. Therefore, the victim's web searches just never stop loading.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/9d098ad8-c596-4f33-88a1-f34aa4b0a9d2)

## Perform DNS Spoofing attack using ARP Cache Poisoning attacks
When the ettercap DNS spoofing plugin is activated, it eavesdrops on the victim's DNS queries and replies with a phoney DNS response that includes a phoney IP address. The attacker's computer IP address or any other IP address they want the victim to visit is this false IP address. The victim's DNS queries are picked up by the ettercap DNS spoofing plugin. After capturing a request, the plugin sends the victim's computer a fictitious DNS answer that includes the attacker's IP address or any other address they may have chosen.

First we need go to mousepad /etc/ettercap/etter.conf we need set the ec_uid = 0, ec_gid = 0

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/78806a26-1ac6-4c54-a2a3-8d55d3f1c6a5)

we have remove the hashes from Linux category

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/51ed6bd6-1f1c-4bfe-874d-06ade7f3af5e)

then go to mousepad /etc/ettercap/etter.dns and the domain that we need spoof and add the ip of the attcker system

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/8b8b9dc1-5351-4248-9240-4a7248172aec)

after confguring both this file we need start our own apache server before that go to cd /var/www/html and modify index.html.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/25f1ae08-022a-4fb6-91c4-858f97ea198e)

and then start apache server service apache2 start.And no go to ettercap -G.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/67780a6f-ddf7-42e6-8aae-b7c8ae205c09)

after starting after few seconds we need to press the stop on the bottom left side.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/2e494bd1-132e-41d6-8805-647f9b3209f2)

after that we need scan for the network which means the connected device ans will display some host lists.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/514abbfd-82b5-43b7-b983-c41b09a890ce)

then we need go to the host list and we need all the hosts in target 1 or target2.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/45618631-df8b-437a-9917-7c6dafcdcb34)

and go to plugins and select mange plugins the click on dns spoffing and it will show activating it.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/a6684ae8-e43c-4adb-b797-ac41fc05b1a7)

then select arp spoffing and click ok.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/7e474895-c864-40fc-8597-23bc00d9654c)

and go to victims machine and check if the attack is sucessfull.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/3f15f5a6-f1ed-4121-b5e8-d9a457ed568e)

IDENTIFY THE SOURCE OF THE ATTACK JUST BY USING SPLUNK LOGS

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/75df0303-ca15-4129-908f-2ca8811843b8)

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/5dece602-b5b9-4c1a-ad9c-6ef9a1ebbc88)

## ICMP redirect (ARP poisoning)
Now, open Ettercap and start host scanning then, add victim’s IP to target 1 and default gateway to target 2

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/0614e5ba-7688-4355-8aac-72f9962ff542)

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/6f3a5ff8-01af-4282-96c0-d53865890a98)

After adding the respective hosts as targets start Arp poisoning. And after starting ARP poisoning simultaneously run the Wireshark in the background.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/6c480d04-ede6-40ec-8165-86a13298176b)

Choose icmp redirect and add the mac address and ip address of the default gateway.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/1316b24d-a4ee-480e-a161-ba4afcf2fbef)

As we can see , the redirected message displayed in wireshark.

![image](https://github.com/RagulKrishnan21/LAN-Based-Insider-Attacks/assets/140303514/8f282f9a-66bd-4ae8-8e8d-64c6a2016200)
