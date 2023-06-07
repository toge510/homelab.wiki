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