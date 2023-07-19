Multipass is a tool to generate cloud-style Ubuntu VMs quickly on Linux, macOS, and Windows.

* `multipass get --keys`: Obtain the full list of available settings
* `multipass networks`: List network interfaces that multipass can connect instances to. 
* `multipass set local.bridged-network=<Network interface name>`: Set bridge network
* `multipass launch --bridged -n <Instance name>`: Launch instance with bridge network

References

* [Multipass CLI commands](https://multipass.run/docs/multipass-cli-commands)