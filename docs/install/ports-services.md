# Ports & Services
AllStarLink applications use various network ports for operation. Some ports may require on-host or network-level access depending on your network setup.

!!! note "ASL3 Appliance"
    The ASL3 Appliance package manages these for you and are controlled
    using the Firewalld system configured via Cockpit.

| Port | Service(s) | Purpose | From Local Network | Internet | Notes |
| -- | -- | -- | -- | -- | -- |
| **TCP/22** | SSH | Linux console/CLI access | Yes | Optional | |
| **UDP/67** | DHCP Client | DHCP client for access assignment | Yes | Never | |
| **TCP/80** | HTTP | ASL Web UI<br>Cockpit<br>Allmon3 | Yes | Optional | |
| **TCP/443** | HTTPS | ASL Web UI<br>Cockpit<br>Allmon3 | Yes | Optional | |
| **UDP/1667** | Voter | VOTER/RTCM connections to Asterisk | Required if using a VOTER/RTCM, otherwise no | Required if using a VOTER/RTCM, otherwise no | |
| **UDP/4569** | IAX2 | Asterisk/app\_rpt | Required | Required | If using a non-standard UDP port for IAX2 connections then that port must be permitted instead. |
| **TCP/5038** | Asterisk AMI | Asterisk AMI interface | Optional | Optional | Enable only if using Allmon3 on another host to monitor the system. In those cases, permit inbound access only sourced from the IP(s) requiring the access. |
| **UDP/5198** | Echolink | Echolink | Required if using `chan_echolink`, otherwise no |Required if using `chan_echolink`, otherwise no |
| **UDP/5199** | Echolink | Echolink | Required if using `chan_echolink`, otherwise no |Required if using `chan_echolink`, otherwise no |
| **UDP/5353** | mDNS | Automatic `.local` DNS names | Yes | Never | ASL3 Appliance only |
| **TCP/9090** | HTTPS (Cockpit) | Cockpit Admin | Yes | Optional |

## Network Address Translation (NAT)

Network Address Translation (NAT) allows multiple devices in a private network to access the internet using a single public IP address. This is commonly encountered in home/residential networks. For proper operation, the following ports must be NAT'd into the IP address of your AllStarLink system:

| Port | Service(s) | Purpose | Notes |
| -- | -- | -- | -- |
| **UDP/4569** | IAX2 | Asterisk/app\_rpt | If using a non-standard UDP port for IAX2 connections then that port must be NAT'd instead. |

!!! warning "NAT of IAX2 is Required"
    Due to how NAT works, it may appear that your system works without configuring it on your router. However depending on a variety of factors, it may appear during an initial test that is is not required. However, you **MUST** implement the inbound NAT or the system will not work properly over time.

Other ports above may require inbound NAT depending on your use case.

## Carrier-Grade Network Address Translation (CGNAT)

Currently, AllStarLink is incompatible with networks using CGNAT. See the [compatibility note](../basics/incompatibles#asl-nodes-on-mobile-hotspots) for more information.