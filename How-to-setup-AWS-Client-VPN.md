# Architecture

![image](https://github.com/user-attachments/assets/4607dc21-a17d-489e-9af2-6bef6499176f)

1. Create certificates/keys for Mutual Authentication
2. d

## 1. Create certificates/keys for Mutual Authentication

* Create server and client Certificates and keys
* Upload to ACM

### Create server and client Certificates and keys

Run the following commands from my linux machine where AWS Cli has been installed.

```
git clone https://github.com/OpenVPN/easy-rsa.git
cd easy-rsa/easyrsa3
```

Initialize PKI environment

```
./easyrsa init-pki
```

Create new Certification Authority(CA)

```
./easyrsa build-ca nopass
```

Generate the server certificate and key

```
./easyrsa build-server-full server nopass
```
