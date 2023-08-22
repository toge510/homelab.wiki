Follow [Network File System (NFS)](https://ubuntu.com/server/docs/service-nfs).

## NFS server

Configure the directories to be exported by adding the following line to the `/etc/exports`.

```
/share 192.168.11.0/255.255.255.0(rw,no_subtree_check)
```

Apply the new config.

```
sudo exportfs -ra
```

## NFS client (homelab)

Use the mount command to mount a shared NFS directory from homelab.

```
sudo mount 192.168.11.100:/share /share/
```

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/fbe4066e-2851-4025-a4ca-91f39447dee9" width=560>
</div>