# Overview
In Lab 2-2 we pinged devices and used Wireshark to view the source and destination of the request and response packets from those pings.
# Commands/Instructions
### Default Gateway
The IP address of the default gateway is 192.168.1.250. The default gateway is the default location where packets are sent to so they can they be sent outside of the local network.
### MAC Address
An identifying address for network devices that is set by the manufacturer.
# Questions
### What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?
The MAC address of my workstation is 08:00:27:e8:4a:db, and the MAC address of the Default Gateway Router is 00:00:5e:00:01:ca.
### Compare the source/destination MAC address with the MAC addresses captured above. Are they the same or different? Discuss why they are the same or different.
The MAC addresses are the same. The workstation MAC address is the same since I the lab was done using the same device throughout, so the device sending the pings never changed. The destination MAC address stayed the same since the workstation does not have a direct connection to www.timeslive.co.za, and so it data must be transported through multiple place, which requires it starts at the default gateway.
# Troubleshooting
### Kali Linux VM Wouldn't Log In
* Doubled the RAM and processors available to the VM: Did not work
* Reinstalled
 the VM: Worked
### Couldn't Run Wireshark .EXE
* Kali Linux has a pre-installed version of Wireshark, which can be run as an app: Worked
# Screenshots

### The MAC address of the default gateway, the destination of the ping (red)
### The MAC address of the workstation, the source of the request ping (blue)
<img width="505" height="353" alt="MACRequest" src="https://github.com/user-attachments/assets/a106562c-d4fc-46c4-8b64-a863b91fd109" />

### The MAC address of the workstation, the destination of the response ping (red)
### The MAC address of source of the response ping, not the origin of the packet, but the last device necessary to deliver the packet (blue)
<img width="506" height="350" alt="MACResponse" src="https://github.com/user-attachments/assets/e612fba5-47c0-4c7e-bbbf-db9db9cc8090" />

### The IP address of www.timeslive.co.za (red)
<img width="416" height="529" alt="SiteIP" src="https://github.com/user-attachments/assets/7764d9da-8904-4816-8204-491b7f6b25ff" />

### The MAC address of the default gateway, the destination of the ping, since the packet must be sent through the default gateway to then travel to end destination (red)
### The MAC address of the workstation, the source of the request ping (blue)
<img width="505" height="385" alt="TimesLiveRequest" src="https://github.com/user-attachments/assets/12c92354-7820-4654-adad-cc441cb4e7ca" />
