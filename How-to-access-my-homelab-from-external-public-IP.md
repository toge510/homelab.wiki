Can access homelab via xserver from the external public IP.

* `homelab`: 192.168.11.2 (private IP address)
* `xserver`: 183.XXX.XX.X (public IP address)

To access homelab from the xserver, reverse ssh tunnel needs to be established.

## Create reverse ssh tunnel on homelab

Run the following command on homelab

```
ssh -p 10022 -f -T -N -C -R 2222:localhost:22 <xserver's user>@<xserver's IP address>
```

## Access homelab via xserver from the external public IP

Access xserver

```
ssh -p 10022 <xserver's user>@<xserver's IP address>
```

Access homelab from xserver

```
ssh -p 2222 <homelab's user>@localhost
```
