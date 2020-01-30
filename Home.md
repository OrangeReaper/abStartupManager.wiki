Welcome to the abStartupManager wiki!

abStartupManager's aim is to ensure VPN Connectivity is maintained; however additional measures are needed to ensure more complete  protection 

# DNS Leaks
To protect against DNS Leaks use DNS servers provided by your VPN Provider

This can be done like this...(Ubuntu Desktop, Setup Static Address)

1. Select '''Settings > Network''' then click the Gear Icon next to '''Wired'''
2. in the IPv4 tab set
*  **IPV4 Method** to *Manual*
* *Address* to **192.168.1.113** (eg, as required)
* *Netmask* to **255.255.255.0**, and
* *Gateway* to **192.168.1.1** (eg: Address of router)
* **DNS** to *192.168.1.93, 192.168.1.189* (eg: NordVPN DNS Servers)


