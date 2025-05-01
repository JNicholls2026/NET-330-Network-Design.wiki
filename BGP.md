## BGP

```
config t

router bgp 40000

network 192.168.0.1 mask 255.255.255.0

bgp router-id (ip-address)

timers bgp 70 120

bgp fast-external-fallover

bgp log-neighbor-changes

end

sh ip bgp
```