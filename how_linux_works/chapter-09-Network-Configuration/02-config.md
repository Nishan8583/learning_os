Do the same for following:

# Linux Networking Notes: Network Interfaces and Configuration

Based on How Linux Works, Sections 9.10–9.13.

## 1. Understanding Kernel Network Interfaces

The Linux kernel separates the physical layer from the internet layer (IP). A kernel network interface connects these layers, allowing IP configuration to be associated with the underlying network hardware.

For example:

- Physical layer: Ethernet or Wi-Fi hardware and its driver.
    
- Internet layer: IPv4/IPv6 addresses, subnets, and routing.
    
- Kernel network interface: Connects the hardware-side networking to the IP-side configuration.
    

### Network interface names

Linux network interfaces may have names such as:

|Name|Meaning|
|---|---|
|`enp0s31f6`|Predictable name commonly associated with an Ethernet device and its hardware location.|
|`eth0`|Traditional name for the first Ethernet interface.|
|`wlan0`|Traditional name for a wireless interface.|
|`lo`|Loopback interface used for communication within the host.|

On many Linux systems using `systemd`, traditional names are replaced with predictable network interface names, which are designed to remain consistent across reboots.

### Inspecting a network interface

```
ip address show
```

Example output:

`2: enp0s31f6: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP link/ether 40:8d:5c:fc:24:1f inet 10.23.2.4/24 inet6 2001:db8:8500:e:52b6:59cc:74e9:8b6e/64 scope global inet6 fe80::d05c:97f9:7be8:bca/64 scope link`

Important fields:

- Interface index (`2`): The kernel's numerical identifier for the interface.
    
- `UP`: The interface is administratively enabled.
    
- `LOWER_UP`: The underlying link layer reports that the link is up.
    
- `mtu 1500`: Maximum Transmission Unit; the maximum packet size at the IP layer that can normally be transmitted without fragmentation at this interface.
    
- `link/ether`: The Ethernet MAC address.
    
- `inet`: IPv4 address.
    
- `inet6`: IPv6 address.
    

The `ip` command primarily manages network interfaces and their software configuration. For more detailed Ethernet hardware settings, use `ethtool`.

## 2. Introduction to Network Interface Configuration

To connect a Linux machine to a network, four basic steps are involved.

1. Detect and initialize hardware. The kernel needs a suitable driver for the network device. If the device is recognized, it can appear in `ip address show` even before it has an IP address.
    
2. Configure the physical connection. For Wi-Fi, this may involve selecting a network name (SSID), authenticating, and establishing an encrypted connection.
    
3. Configure IP addresses and subnets. Assign IPv4 and/or IPv6 addresses to the kernel network interface.
    
4. Configure routing. Add any necessary routes, including a default gateway for destinations outside directly connected networks.
    

These steps connect the hardware, IP addressing, and routing pieces into a functioning network connection.

## 3. Manually Configuring Network Interfaces

Manual configuration is useful for experiments and troubleshooting, but it can be error-prone. Most systems use a network manager or configuration framework for persistent setup.

### Add an IP address

Syntax:

```
sudo ip address add address/subnet dev interface
```

Example:

```
sudo ip address add 10.23.2.4/24 dev enp0s31f6
```

This assigns the IPv4 address `10.23.2.4` with a `/24` prefix to `enp0s31f6`.

- `address/subnet`: IP address and prefix length.
    
- `dev`: Specifies the network device.
    
- `enp0s31f6`: The interface being configured.
    

The same general command supports IPv6 addresses, although IPv6 may require additional parameters depending on the address and configuration.

Important: `ip address add` changes the running network configuration. By itself, it does not establish a persistent configuration across reboots.

## 4. Manually Adding and Deleting Routes

An IP address allows an interface to participate in an IP subnet, but the kernel also needs routing information to determine where to send packets.

### Add a default route

```
sudo ip route add default via 10.23.2.1 dev enp0s31f6
```

This tells the kernel to send packets without a more specific matching route through gateway `10.23.2.1`, using interface `enp0s31f6`.

The gateway must be reachable through a locally connected network.

### Delete the default route

```
sudo ip route del default
```

This removes the default route. Other routes remain unless separately removed.

### Add a route to a specific subnet

Suppose:

- Local subnet: `10.23.2.0/24`
    
- Destination subnet: `192.168.45.0/24`
    
- Router for the destination subnet: `10.23.2.44`
    

Command:

```
sudo ip route add 192.168.45.0/24 via 10.23.2.44
```

This directs traffic destined for `192.168.45.0/24` through `10.23.2.44`.

### Delete a specific route

```
sudo ip route del 192.168.45.0/24
```

You do not need to specify the gateway when deleting the route in this example.

### Why routing requires more than adding one route

The destination subnet must also have a valid return path to the source subnet.

For example, if a host in `192.168.45.0/24` receives a packet from `10.23.2.4`, it needs a route back to `10.23.2.0/24`. Without a valid return route, communication may fail even though the outgoing route is correct.

Practical principle: Keep host routing simple where possible. Hosts usually need their connected routes and a default route; routers should generally handle traffic between multiple local subnets.

## 5. Boot-Activated Network Configuration

Manually running `ip` commands configures the current running system. To restore network settings automatically after reboot, Linux needs a persistent configuration mechanism.

Historically, boot scripts ran commands to configure network interfaces. Tools such as `ifup` and `ifdown` were used to bring interfaces up and down using distribution-specific configuration files.

### Why different configuration tools exist

Network configuration involves multiple components:

- Kernel drivers and network interfaces.
    
- IP addresses and routing.
    
- Wi-Fi authentication and encryption.
    
- User-space services that monitor connectivity.
    

Because these responsibilities span different components, Linux distributions have adopted different network management tools. Configuration files for one tool are not necessarily compatible with another.

### Netplan

Netplan provides a unified way to describe network configuration using YAML files.

- Configuration directory: `/etc/netplan`
    
- Configuration format: YAML
    
- Supported backends mentioned in the source: `NetworkManager` and `systemd-networkd`
    

Netplan translates the configuration into settings used by the underlying network management service. It does not independently perform all network management itself.

Conceptually:

`Netplan YAML configuration | v Netplan | v NetworkManager or systemd-networkd | v Linux kernel network interfaces`

Key takeaway: Persistent network configuration is normally managed through the system's configured network management framework rather than a series of manually entered `ip` commands.

## 6. Problems with Manual and Boot-Time Configuration

Traditional boot scripts work well for fixed network configurations, but modern networks change dynamically.

### Dynamic IP addressing

Many hosts do not use permanently assigned IP addresses. Instead, they receive network configuration when connecting to a network.

For IPv4, DHCP (Dynamic Host Configuration Protocol) commonly supplies network information, such as:

- IP address.
    
- Subnet information.
    
- Default gateway.
    
- Other network settings, depending on the DHCP configuration.
    

IPv6 supports mechanisms for hosts to configure themselves to a certain extent, as well as other methods of obtaining network configuration.

### Challenges network managers must handle

A network manager needs to answer several questions:

1. Which interface should be used when multiple wired or wireless interfaces are available?
    
2. How should the physical connection be established?
    
3. How should IP addresses, subnets, and routes be configured?
    
4. How can users select networks and change connectivity options?
    
5. What should happen if a network interface loses connectivity?
    

For Wi-Fi, this also includes selecting a network name, authentication, and encryption.

A network management service can monitor the physical network, select an appropriate connection, configure the kernel interfaces, and react to connectivity changes. This is more flexible than relying solely on static boot scripts.