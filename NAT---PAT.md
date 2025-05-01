## Static NAT Example

```
int fa0/0
ip address 192.168.1.1 0.0.0.255
ip nat inside
no shut
exit

int fa0/1
ip address 203.0.113.2 0.0.0.255
ip nat outside
no shut
exit
```

## NAT PAT Example

```
int fa0/0
ip nat inside
int fa0/1
ip nat outside
access-list 1 permit 10.0.0.0 0.0.0.255
exit
ip nat inside source list 1 int fa0/1 overload
exit
```