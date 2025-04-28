## DHCP Server in PT

**Create DHCP Pools:**

1. Add a server: From the bottom device panel, go to End Devices > Server and place it on the workspace.

2. Configure the server:

   * Click the Server.

   * Go to the Config tab.

   * Select DHCP from the left.

   * Click Add to create a new pool.

   * Fill in:

      * Pool Name (The Default is serverPool)

      * Default Gateway

      * DNS server

      * Start IP Address (first usable IP)

      * Subnet Mask

      * Maximum Number of Users (how many IPs the server can lease)

**IP Helper Address**

ip helper-address forwards UDP broadcasts (like DHCP Discover) to the server.

```
en

config t

int (whatever interface it is on vlan or otherwise)

ip helper-address (dhcp address)
```