# Overview
In this lab I used Wireshark to analyze how Traceroute determines the path of routers to a specific destination.

# Commands/Instructions
### tracert (IP address)
Command, traces the route a packet takes to the desired IP address.

### Time To Live (TTL)
The amount of hops a packet can do before it's discarded.

### Traceroute How?
Traceroute sends packet with increasing longer TLL. After each packet is discarded, it returns the IP of where it landed. For example, traceroute sends out a packet with ttl = 1, and so the packet is discarded after the first hop, and returns that destination. Traceroute continues increasing the ttl, giving it the IP of the second, third, etc.

# Screenshots
Captured Traceroute packets in Wireshark

<img width="1062" height="338" alt="image" src="https://github.com/user-attachments/assets/0bf891ab-ac83-4aca-9af8-dd591407bdf7" />
