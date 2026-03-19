# Overview
In this lab I used Wireshark to analyze how Traceroute determines the path of routers to a specific destination.

# Commands/Instructions
### tracert (IP address)
Command, traces the route a packet takes to the desired IP address.

### Time To Live (TTL)
The amount of hops a packet can do before it's discarded.

### Traceroute How?
Traceroute sends packets with an increasingly larger TLL. After each packet reaches its maximum hops and is discarded, it returns the IP address of where it landed. For example, traceroute sends out a packet with TTL = 1, and so the packet is discarded after the first hop, and returns that destination. Traceroute continues increasing the TTL, giving it the hop IP addresses of the second, third, and so on hops. Traceroute then uses those IP addresses to determine the route. 

# Screenshots
Captured Traceroute packets in Wireshark

<img width="1062" height="338" alt="image" src="https://github.com/user-attachments/assets/0bf891ab-ac83-4aca-9af8-dd591407bdf7" />
