## Cisco Multi Layer Switches & Clearing Config

Allow Routing

```
ip routing
```

Assigning IP Addresses is done via VLANs

```
config t
int vlan x
ip address x.x.x.x x.x.x.x
```

Naming Vlans:

```
vlan x

name vlan_name
```

Trunk ports on Multi-Layer Switches

```
switchport mode trunk

switchport trunk encapsulation dot1q
```

Resetting A Switch

```
en

write erase

y

reload
```