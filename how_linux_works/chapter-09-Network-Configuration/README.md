# Commands

- The kernel chooses the route with the longest matching destination prefix (Longest Prefix Match), prioritizing the most specific route over broader routes like the default route (`0.0.0.0/0`).


| Command                                                 | Meaning                                                                                                  |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ip address show`                                       | Display IP addresses assigned to network interfaces, including IPv4 and IPv6.                            |
| `ip -6 address show`                                    | Display IPv6 addresses assigned to interfaces.                                                           |
| `ip -4 address show`                                    | Display IPv4 addresses assigned to interfaces.                                                           |
| `ip route show`                                         | Display the IPv4 routing table by default.                                                               |
| `ip -6 route show`                                      | Display the IPv6 routing table.                                                                          |
| `ip -4 route show`                                      | Display the IPv4 routing table.                                                                          |
| `ip link show`                                          | Display network interfaces and their link-layer state.                                                   |
| `ip -6 route get 2001:4860:4860::8888`                  | Show the route the kernel would use to reach the specified IPv6 destination.                             |
| `::1`                                                   | IPv6 loopback address, equivalent to `127.0.0.1` in IPv4.                                                |
| `::/0`                                                  | IPv6 default-route prefix; matches any IPv6 destination.                                                 |
| `2000::/3`                                              | IPv6 global unicast address range.                                                                       |
| `fe80::/10`                                             | IPv6 link-local address range.                                                                           |
| `ping 127.0.0.1`                                        | Sends ICMP packet                                                                                        |
| `host www.example.com`                                  | Looks up host.                                                                                           |
| `ip link show`                                          | Display network interfaces and link-layer status.                                                        |
| `ethtool enp0s31f6`                                     | Display detailed Ethernet device settings and capabilities.                                              |
| `sudo ip address add 10.23.2.4/24 dev enp0s31f6`        | Assign an IPv4 address and subnet prefix to an interface.                                                |
| `sudo ip address add 2001:db8::10/64 dev enp0s31f6`     | Assign an IPv6 address and prefix to an interface.                                                       |
| `ip route show`                                         | Display the IPv4 routing table by default.                                                               |
| `sudo ip route add default via 10.23.2.1 dev enp0s31f6` | Add a default route through the specified gateway and interface.                                         |
| `sudo ip route del default`                             | Delete the default route.                                                                                |
| `sudo ip route add 192.168.45.0/24 via 10.23.2.44`      | Route traffic for a specific subnet through the specified gateway.                                       |
| `sudo ip route del 192.168.45.0/24`                     | Delete the route to the specified subnet.                                                                |
| `ifup eth0`                                             | Request that the configured `eth0` interface be brought up using the system's `ifup` implementation.     |
| `ifdown eth0`                                           | Request that the configured `eth0` interface be brought down using the system's `ifdown` implementation. |
| `ip address show dev enp0s31f6`                         | Display address information for a specific interface.                                                    |
