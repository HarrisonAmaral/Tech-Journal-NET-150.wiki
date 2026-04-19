# Overview
In this lab I troubleshot broken virtual networks within Packet Tracer.

# Commands/Instructions

### Follow the Path method

Follow a packet to find where it fails. Great way to determine the rough area of where the problem lies.

### Divide and conquer

Check sections of the network to deduce where the problem lies. Good way determine the issue in a large network with many parts and sections.

# Steps

### Challenge 1

Checked if both laptops could ping the router, telling me the switches weren’t the problem

Checked the router’s configurations, where nothing wrong caught my attention

Checked Foster laptop’s configurations, where nothing wrong caught my attention

Checked Skiff laptop’s configurations, where the empty default gateway caught my attention

Set the default gateway

Tested a ping between the laptops, which resulted in a successful ping

### Challenge 2

Noticed the cable was marked red, meaning the connection wasn’t working

Check to see if the port was turned on within the router, noticed it was off and unconfigured

Configured the port and turned it on

Tested a ping between the laptops, which resulted in a successful ping

### Challenge 3

Tested pings from PC0 through PC3 to the router, which resulted in failed pings

Checked the routers port connections, which I noticed were swapped

Unwired the rewired the cables to be attached to the proper ports

Tested pings between the PCs, all of which resulted in successful pings

### Challenge 4

Tested to see how far pings from PC0 and PC1 could make it, both successfully pinged Router2, but failed to ping Router3

Checked Router3’s static routes, and saw that the static route for the network 192.168.10.0 was missing

Added the static route

Tested a ping between the laptops, which resulted in successful pings

### Challenge 5

Tested a ping between Clinic PC1 and Guest Laptop 1, which resulted in a successful ping

Tested a ping between Clinic PC2 and Guest Laptop 2, which resulted in a failed ping

Checked the port connections on the 2nd Floor switch

Noticed the port for Guest Laptop 2 was configured for VLAN 1

Changed the configured VLAN to 20, the correct VLAN for guest laptops

Tested pings between the devices, all of which resulted in successful pings

# Screenshots

### Challenge 1
<img width="694" height="673" alt="image" src="https://github.com/user-attachments/assets/dd281993-0798-4b2d-bd10-7c0d36930fab" />

### Challenge 2
<img width="684" height="674" alt="image" src="https://github.com/user-attachments/assets/47f6a5d1-ffdc-4855-acd8-5769ec36095a" />

### Challenge 3
<img width="307" height="113" alt="image" src="https://github.com/user-attachments/assets/441fd1f9-d509-44c0-bf68-faf140f4dee6" />

### Challenge 4
<img width="689" height="453" alt="image" src="https://github.com/user-attachments/assets/6ff51142-b147-4c67-8d11-cb3f12e19aae" />

### Challenge 5
<img width="693" height="370" alt="image" src="https://github.com/user-attachments/assets/eaec1189-f74f-4345-be03-1004245b83f9" />