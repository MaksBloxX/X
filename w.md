# Computer Networks Lab Report
## Experiment No. 01: Network Configuration

### 1. Objective / Aim

- To identify the computer's hostname and network adapters.
- To display the IP address, subnet mask, and default gateway.
- To examine detailed network configuration.
- To identify the MAC address of network adapters.

### 2. Theoretical Background

Network Configuration is the process of identifying and examining a computer's network settings. Windows Command Prompt provides different commands to display network information such as IP address, subnet mask, default gateway, DNS server, and MAC address.

### 3. Commands / Procedure

**Step 1: Display Computer Name**

```cmd
hostname
```
Displays the computer's hostname.

**Step 2: Display Basic IP Configuration**

```cmd
ipconfig
```
Displays the IPv4 address, subnet mask, and default gateway.

**Step 3: Display Detailed IP Configuration**

```cmd
ipconfig /all
```
Displays detailed network information, including hostname, MAC address, DHCP, and DNS servers.

**Step 4: Display MAC Addresses**

```cmd
getmac /v
```
Displays the MAC addresses and network adapter information.

### 4. Result

The computer's network configuration was successfully examined. The hostname, IPv4 address, subnet mask, default gateway, DNS information, and MAC address were displayed using Windows CMD commands.


Experiment No. 02: Test Network Connectivity Using PING

1. Objective / Aim

To understand the working principle of the PING command.

To test the local TCP/IP stack using the loopback address.

To verify connectivity with the default gateway and internet.

To test network connectivity using IP addresses and domain names.

2. Theoretical Background

PING is a network utility that uses ICMP (Internet Control Message Protocol) Echo Requests to test network connectivity. It measures the round-trip time between the source computer and destination and displays packet loss information.

4. Result

The PING command was used to test connectivity with the local TCP/IP stack, default gateway, public IP address, and domain name. The results displayed reply messages, round-trip time, and packet loss statistics.


Experiment No. 03: Investigate DNS Resolution

1. Objective / Aim

To understand the basic concept of DNS resolution.

To resolve domain names into IP addresses.

To examine different DNS record types.

To inspect and clear the local DNS cache.

2. Theoretical Background

DNS (Domain Name System) translates human-readable domain names into IP addresses. The nslookup command is used to query DNS servers and examine DNS records. Windows also stores recent DNS queries in a local cache.

4. Result

DNS resolution was successfully investigated using different CMD commands. Domain IP addresses, MX records, NS records, and cached DNS information were examined. The local DNS cache was also cleared successfully.

1. Objective / Aim

To trace the hop-by-hop path of packets to a remote server.

To measure response time and packet loss along the route.

To examine the local routing table.

To understand how routers forward packets across a network.

2. Theoretical Background

Packet tracing shows the path packets travel from the source computer to a destination through different routers. The tracert command uses TTL (Time To Live) values to identify each hop. The pathping command measures packet loss, while route print displays the local routing table.

4. Result

Successfully traced packet routes, examined hop-by-hop response times, analyzed packet loss, and viewed the local routing table.

