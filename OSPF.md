## OSPF

Enabling

```
config t

router ospf 100

network 192.168.0.1 0.0.0.255 area 20

end
```

Parameters

```
config t

int fa0/0

ip ospf cost (cost)

ip ospf retransmit-interval (seconds)

ip ospf transmit-delay (seconds)

ip ospf priority (number-value)

ip ospf hello-interval (seconds)

ip ospf dead-interval (seconds)

ip ospf authentication-key (key)

ip ospf message-digest-key (key-id) md5 (key)

ip ospf authentication [message-digest | null]

end
```