# Setup
Note: Cisco Packet Tracer may crash shortly after loading the file.

If this occurs:
1. disconnect all routers from the Internet router
2. Wait for the DHCP packets to be sent (the connections coming from the switches should turn green)
3. Connect the Sales router to the Internet router using the automatic connection tool.
4. Wait for the routers to establish the OSPF routing.
5. Repeat step 3 for the HQ router
6. Repeat step 3 for the Finances router


# Network Details

VPN / isakmp key: h3Nb5T34tu6dtd68cvy3241v
# Sales
Sales Wifi Password: p@ssw0rd!
Devices:
- PC A1-A4
- PC Guest
- Printer-A5
- Access Point-Sales
	- Laptop-A6
- Access Point-Guest
	- Laptop0
	- Smartphone0
	- Smartphone1
- Sever-Sales
	- IP Address: 192.168.10.2
	- DHCP:
		- Start 192.168.10.3 , max 128 users
- Sever-Guest
	- IP Address: 192.168.20.2
	- DHCP:
		- Start 192.168.20.3 , max 128 users
VLAN:
- Sales 10 
- Guest 20
## Router A 
- GigabitEthernet0/0.10 - 192.168.10.1/24
- GigabitEthernet0/0.20 - 192.168.20.1/24
- GigabitEthernet0/1 - 10.0.0.1/24
- Tunnel0 - 172.16.12.1/30
- Tunnel1 - 172.16.13.1/30
### OSPF
- router -id 1.1.1.1
- network 10.0.0.0 0.0.0.3 area 0
- network 192.168.10.0 0.0.0.255 area 0
- network 172.16.12.0 0.0.0.3 area 0
- network 172.16.13.0 0.0.0.3 area 0
### VPN
- crypto isakmp policy 10
- encryption aes
- authentication pre-share
- group 5

- crypto isamkp key h3Nb5T34tu6dtd68cvy3241v address 10.0.1.1
- crypto isamkp key h3Nb5T34tu6dtd68cvy3241v address 10.0.2.1

- crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

- access-list 101 permit gre host 10.0.0.1 host 10.0.1.1
- access-list 102 permit gre host 10.0.0.1 host 10.0.2.1

- crypto map VPN-MAP 10 ipsec-isakmp
- set peer 10.0.1.1
- set transform-set VPN-SET
- match address 101

- crypto map VPN-MAP 20 ipsec-isakmp
- set peer 10.0.2.1
- set transform-set VPN-SET
- match address 102

- interface GigabitEthernet0/0
- crypto map VPN-MAP
#### Tunnels
- interface tunnel 0
- ip address 172.16.12.1 255.255.255.252
- tunnel source GigabitEthernet0/0
- tunnel destination 10.0.1.1
- tunnel mode gre ip
- no shutdown

- interface tunnel 1
- ip address 172.16.13.1 255.255.255.252
- tunnel source GigabitEthernet0/0
- tunnel destination 10.0.2.1
- tunnel mode gre ip
- no shutdown
#### Guest Network
- ip access list extended GUEST-ISOLATION
	- deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.225
	- deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.225
	- deny ip 192.168.20.0 0.0.0.255 192.168.40.0 0.0.0.225

	- deny ip 192.168.20.0 0.0.0.255 172.16.0.0 0.0.255.255
	- deny ip 192.168.20.0 0.0.0.255 10.0.0.0 0.255.255.255

	- permit ip 192.168.20.0 0.0.0.255 any


# HQ
HQ Wifi Password: asdf1234
Devices:
- PC B1-B3
- Printer-B5
- Access Point-HQ
	- Laptop-B6
- Sever-HQ
	- IP Address: 192.168.30.2
	- DHCP:
		- Start 192.168.30.3 , max 128 users
VLAN:
- Management 30
## Router B
- GigabitEthernet0/0.30 - 192.168.30.1/24
- GigabitEthernet0/1 - 10.0.1.1/24
- Tunnel0 - 172.16.12.1/30
- Tunnel1 - 172.16.13.1/30
### OSPF
- router -id 2.2.2.2
- network 10.0.1.0 0.0.0.3 area 0
- network 192.168.30.0 0.0.0.255 area 0
- network 172.16.12.0 0.0.0.3 area 0
- network 172.16.23.0 0.0.0.3 area 0
### VPN
- crypto isakmp policy 10
- encryption aes
- authentication pre-share
- group 5

- crypto isamkp key h3Nb5T34tu6dtd68cvy3241v address 10.0.0.1
- crypto isamkp key h3Nb5T34tu6dtd68cvy3241v address 10.0.2.1

- crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

- access-list 101 permit gre host 10.0.1.1 host 10.0.0.1
- access-list 102 permit gre host 10.0.1.1 host 10.0.2.1

- crypto map VPN-MAP 10 ipsec-isakmp
- set peer 10.0.0.1
- set transform-set VPN-SET
- match address 101

- crypto map VPN-MAP 20 ipsec-isakmp
- set peer 10.0.2.1
- set transform-set VPN-SET
- match address 102

- interface GigabitEthernet0/0
- crypto map VPN-MAP
#### Tunnels
- interface tunnel 0
- ip address 172.16.12.2 255.255.255.252
- tunnel source GigabitEthernet0/0
- tunnel destination 10.0.0.1
- tunnel mode gre ip
- no shutdown

- interface tunnel 1
- ip address 172.16.23.1 255.255.255.252
- tunnel source GigabitEthernet0/0
- tunnel destination 10.0.2.1
- tunnel mode gre ip
- no shutdown

# Finances
Finances Wifi Password: fin54321
Devices:
- PC C1-C3
- Access Point-Sales
	- Laptop-C4
- Sever-Sales
	- IP Address: 192.168.40.2
	- DHCP:
		- Start 192.168.40.3 , max 128 users
VLAN:
- Finances 40
## Router C
- GigabitEthernet0/0.40 - 192.168.40.1/24
- GigabitEthernet0/1 - 10.0.2.1/24
- Tunnel0 - 172.16.13.1/30
- Tunnel1 - 172.16.23.1/30
### OSPF
- router -id 3.3.3.3
- network 10.0.2.0 0.0.0.3 area 0
- network 192.168.40.0 0.0.0.255 area 0
- network 172.16.13.0 0.0.0.3 area 0
- network 172.16.23.0 0.0.0.3 area 0
### VPN
- crypto isakmp policy 10
- encryption aes
- authentication pre-share
- group 5

- crypto isamkp key h3Nb5T34tu6dtd68cvy3241v address 10.0.0.1
- crypto isamkp key h3Nb5T34tu6dtd68cvy3241v address 10.0.2.1

- crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

- access-list 101 permit gre host 10.0.2.1 host 10.0.0.1
- access-list 102 permit gre host 10.0.2.1 host 10.0.1.1

- crypto map VPN-MAP 10 ipsec-isakmp
- set peer 10.0.0.1
- set transform-set VPN-SET
- match address 101

- crypto map VPN-MAP 20 ipsec-isakmp
- set peer 10.0.1.1
- set transform-set VPN-SET
- match address 102

- interface GigabitEthernet0/0
- crypto map VPN-MAP
#### Tunnels
- interface tunnel 0
- ip address 172.16.13.2 255.255.255.252
- tunnel source GigabitEthernet0/0
- tunnel destination 10.0.0.1
- tunnel mode gre ip
- no shutdown

- interface tunnel 1
- ip address 172.16.23.2 255.255.255.252
- tunnel source GigabitEthernet0/0
- tunnel destination 10.0.2.1
- tunnel mode gre ip
- no shutdown


# "Internet" Router
- GigabitEthernet0/0 - 10.0.0.2/24
- GigabitEthernet0/1 - 10.0.1.2/24
- GigabitEthernet0/2 - 10.0.2.2/24
### OSPF
- router -id 4.4.4.4
- network 10.0.0.0 0.0.0.3 area 0
- network 10.0.1.0 0.0.0.3 area 0
- network 10.0.2.0 0.0.0.3 area 0

# Verification Commands
Show Dynamic Routing:
- show ip ospf neighbor
- show ip route
Verify Tunnels:
- show interfaces tunnel 0
- show interfaces tunnel 1
Verify VPN:
- show crypto isakmp sa
- show crypto ipsec sa
Verify OSPF:
- show ip ospf neighbor
Other:
- show running-config
- show ip interface brief

