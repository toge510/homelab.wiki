```
sudo iptables -vnL FORWARD
```
```
sudo iptables -P FORWARD ACCEPT
```
```
sudo iptables -t nat -vnL POSTROUTING
```
```
sudo iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o enp2s0 -j MASQUERADE
```

* [How to set up a NAT router on a Linux-based computer](https://how-to.fandom.com/wiki/How_to_set_up_a_NAT_router_on_a_Linux-based_computer)
* [iptables wiki](https://ja.wikipedia.org/wiki/Iptables)