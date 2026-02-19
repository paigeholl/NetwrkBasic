# Networking Basics

Before I started working with servers, cloud resources, and security tools, I kept seeing the same networking terms everywhere: TCP/IP, DNS, and DHCP. At first they felt abstract, but once I began building my own labs and troubleshooting real issues, these concepts finally started to make sense in a practical way.

## TCP/IP: How devices talk to each other

TCP/IP is basically the rulebook that lets computers send data back and forth. Every connection, whether it's RDP, web browsing, or file sharing, uses TCP/IP. In my labs, I saw this firsthand when configuring VMs and firewalls. If the IP addressing or ports were wrong, nothing connected. Understanding TCP/IP helped me troubleshoot quickly and know *why* traffic was or wasn't flowing.

## DNS: Turning names into addresses

DNS is what lets you type a name like google.com instead of memorizing an IP address. When I worked with domain controllers and Azure resources, DNS became a big deal. If DNS wasn't resolving correctly, authentication failed, servers couldn't find each other, and services broke.

Name resolution is the glue that holds everything together. It's how devices translate human‑friendly names into the exact IP addresses services rely on. When DNS breaks, almost everything breaks with it.

## DHCP: Automatically giving out IP addresses

DHCP assigns IP addresses so you don't have to configure them manually on every device. In my Windows Server labs, setting up DHCP scopes showed me how networks stay organized and avoided conflicts. It also helped me understand why segmentation, reservations, and lease times matter in real environments.

Lease times control how long a device "owns" an IP address. Short leases help in busy networks where devices come and go, while longer leases reduce traffic and keep things stable in environments where devices rarely change.

## Why these basics matter

Once I started building and troubleshooting my own environments, these concepts stopped being "textbook terms" and became everyday tools. Whether I'm working with VMs, Active Directory, Azure networking, or vulnerability scanners, these fundamentals show up everywhere.
