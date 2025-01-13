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
```
Notice
------
'init-pki' complete; you may now create a CA or requests.

Your newly created PKI dir is:
* /home/goto/easy-rsa/easyrsa3/pki

Using Easy-RSA configuration:
* undefined
```

Create new Certification Authority(CA)

```
./easyrsa build-ca nopass
```
```
.....+......+.+..+.......+...+........+....+...+......+..+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*.........+...........+.+.........+...+.....+............+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*.....+.....+......+................+...+.....+.......+..+..........+...+...+.....+..........+...........+...+.+..+..........+.........+...+..+.........+......+......+....+..................+..................+..+..................+............+...+...+.........+......+.+......+..+...+....+......+..................+.....+.........+.+..+.......+..+...+.+..+....+...............+......+........+.+...............+....................+....+.....+.......+..+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.+.+.....+.......+...+..+...+..........+......+.....+.+..+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*....+.....+.+.........+.....+......+.........+...+......+....+...+...+...........+.............+......+..+....+.........+..+...+....+...+...+............+...+.....+....+..+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*........+........+...+.........+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Common Name (eg: your user, host, or server name) [Easy-RSA CA]:"Demo CA"

Notice
------
CA creation complete. Your new CA certificate is at:
* /home/goto/easy-rsa/easyrsa3/pki/ca.crt

Create an OpenVPN TLS-AUTH|TLS-CRYPT-V1 key now: See 'help gen-tls'

Build-ca completed successfully
```

Generate the server certificate and key

```
./easyrsa build-server-full server nopass
```
```
................+......+.+...+...........+.......+..+.............+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*..+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*.+...............+....+..+...+...+...+.......+...+.........+..+.+..+.......+...+......+.....+.......+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
...+......+.+.........+......+........+......+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*...+...+............+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*...+.+.....+.+.................+...+.........+................+..............+...+.+..............+......+......+.........+......+.+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
-----

Notice
------
Private-Key and Public-Certificate-Request files created.
Your files are:
* req: /home/goto/easy-rsa/easyrsa3/pki/reqs/server.req
* key: /home/goto/easy-rsa/easyrsa3/pki/private/server.key

You are about to sign the following certificate:

  Requested CN:     'server'
  Requested type:   'server'
  Valid for:        '825' days


subject=
    commonName                = server

Type the word 'yes' to continue, or any other input to abort.
  Confirm requested details: yes

Using configuration from /home/goto/easy-rsa/easyrsa3/pki/aeb5fde6/temp.6.1
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'server'
Certificate is to be certified until Apr 18 06:57:05 2027 GMT (825 days)

Write out database with 1 new entries
Data Base Updated

Notice
------
Inline file created:
* /home/goto/easy-rsa/easyrsa3/pki/inline/private/server.inline


Notice
------
Certificate created at:
* /home/goto/easy-rsa/easyrsa3/pki/issued/server.crt
```