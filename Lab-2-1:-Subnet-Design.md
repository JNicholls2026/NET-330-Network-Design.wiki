## Basic Cisco IOS Commands

### Navigating Different Modes

```
en - enters EXEC mode

config t - enter global configuration mode
```

### Specific Interfaces

```
int vlan x - configure x vlan

int fax/x - configure x/x port

int gx/x - same as above for gigibit ports
```

### int ranges

```
int range fax/x-x

int range gx/x-x
```

### Access and Trunk Ports

Access:
```
switchport mode access

switchport access vlan X

no shut
```

Trunk:
```
switchport mode trunk

switchport trunk allowed x,y etc

no shut
```