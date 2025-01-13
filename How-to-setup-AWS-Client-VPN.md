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

Generate the client certificate and key

```
./easyrsa build-client-full client1.domain.tld nopass
```
```
.+...........+.+..+......+......+....+..+.......+...+.....+.........+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*.......+......+........+.......+..+......+.......+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*..+....+........+.......+...+......+......+...........+.......+........+...+......+.........+....+...+.....+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.+.+........+......+....+...+.................+...+...+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*........+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*..+............+............+.....+......+....+..+......+.........+....+.........+.....+.+.........+........+...+....+..+.+..+.+............+.........+....................+.+.....+.......+..+.+.........+.........+.....+.......+........+.......+..+.+......+.....+.+.........+..............+.+..............+....+.....+.+.........+.....+......+.+......+...+..+...+....+..+...+......................+...+...............+......+.........+.....+...+....+...............+.........+.........+..+.........+......+.+..+...+...+...............+.+.........+.....+......+...+..........+..+....+.....+.........+...+.......+..+.+...+...........+...+...+...+.+.....+...+.............+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
-----

Notice
------
Private-Key and Public-Certificate-Request files created.
Your files are:
* req: /home/goto/easy-rsa/easyrsa3/pki/reqs/client1.domain.tld.req
* key: /home/goto/easy-rsa/easyrsa3/pki/private/client1.domain.tld.key

You are about to sign the following certificate:

  Requested CN:     'client1.domain.tld'
  Requested type:   'client'
  Valid for:        '825' days


subject=
    commonName                = client1.domain.tld

Type the word 'yes' to continue, or any other input to abort.
  Confirm requested details: yes

Using configuration from /home/goto/easy-rsa/easyrsa3/pki/130fa39b/temp.6.1
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'client1.domain.tld'
Certificate is to be certified until Apr 18 07:01:30 2027 GMT (825 days)

Write out database with 1 new entries
Data Base Updated

Notice
------
Inline file created:
* /home/goto/easy-rsa/easyrsa3/pki/inline/private/client1.domain.tld.inline


Notice
------
Certificate created at:
* /home/goto/easy-rsa/easyrsa3/pki/issued/client1.domain.tld.crt
```

Copy server and client certificates and keys to one directory

```
mkdir ~/demo
cp pki/ca.crt ~/demo/
cp pki/issued/server.crt ~/demo
cp pki/private/server.key ~/demo
cp pki/issued/client1.domain.tld.crt ~/demo
cp pki/private/client1.domain.tld.key ~/demo
cd ~/demo
ls -l
```
```
-rw------- 1 goto goto 1196 Jan 13 16:05 ca.crt
-rw------- 1 goto goto 4514 Jan 13 16:06 client1.domain.tld.crt
-rw------- 1 goto goto 1704 Jan 13 16:06 client1.domain.tld.key
-rw------- 1 goto goto 4499 Jan 13 16:09 server.crt
-rw------- 1 goto goto 1704 Jan 13 16:06 server.key
```

### Upload the certificate and keys to ACM

```
aws acm import-certificate --certificate fileb://server.crt --private-key fileb://server.key --certificate-chain fileb://ca.crt --region ap-northeast-1
```
```
{
    "CertificateArn": "arn:aws:acm:ap-northeast-1:624838222411:certificate/15aa095d-ff1a-4679-96cd-ea833289381a"
}
```
```
aws acm import-certificate --certificate fileb://client1.domain.tld.crt --private-key fileb://client1.domain.tld.key --certificate-chain fileb://ca.crt --region ap-northeast-1
```
```
{
    "CertificateArn": "arn:aws:acm:ap-northeast-1:624838222411:certificate/66dc5b4a-cb6c-4f32-92e6-69f2a4b6809c"
}
```

![image](https://github.com/user-attachments/assets/724790e1-c880-4b0a-b4ac-edd0f13936b7)

## 2. Setup VPC

### Create VPC and 2 Subnets(private) and route tables

Crate VPC (name=demo) with CIDR 192.168.0.0/16

Create private subnet "demo-app-1" with CIDR 192.168.0.0/24

Create corresponding route table "demo-app-rt" with just a local route & associate with subnet "demo-app-1"

Create private subnet "demo-client-vpn-1" with 192.168.100.0/24 

Create corresponding route table "demo-client-vpn-rt" with just a local route & associate with subnet "demo-client-vpn-1"

Create security group "demo-client-vpn-sg"

Launch application EC2 instance in "demo-app-1" subnet

### Create security group for VPN Target subnet

### Launch application instance in Application subnet