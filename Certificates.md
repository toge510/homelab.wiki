## Security - Certificates

One of the most common forms of cryptography today is **public-key cryptography**. Public-key cryptography utilizes a public key and a private key. The system works by encrypting information using the public key. The information can then only be decrypted using the private key.

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/50f8e54c-14b4-4f30-97aa-f4905e840e6b" width=400>
</div>

A common use for public-key cryptography is encrypting application traffic using a Secure Socket Layer (SSL) or Transport Layer Security (TLS) connection. One example: configuring Apache to provide **HTTPS, the HTTP protocol over SSL/TLS**. This allows a way to encrypt traffic using a protocol that does not itself provide encryption.

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/4aa476f5-b5e8-4901-95d8-5a983c50fe91" width=400>
</div>

A certificate is a method used to distribute a public key and other information about a server and the organization who is responsible for it. **Certificates can be digitally signed by a Certification Authority, or CA**. A CA is a trusted third party that has confirmed that the information contained in the certificate is accurate.



## Types of Certificates

To set up a secure server using public-key cryptography, in most cases, you send your **certificate request (including your public key)**, proof of your company’s identity, and payment to a CA. **The CA verifies the certificate request and your identity, and then sends back a certificate for your secure server**. Alternatively, you can create your own self-signed certificate.

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/938d555b-e4fc-4069-ade7-cff2b0a34606" width=400>
</div>

> Note
> 
> Note that self-signed certificates should not be used in most production environments.

Continuing the HTTPS example, a CA-signed certificate provides two important capabilities that a self-signed certificate does not:

* Browsers (usually) automatically recognize the CA signature and allow a secure connection(![unnamed](https://github.com/toge510/homelab/assets/38236031/cd6b7a3f-76aa-455a-9598-1cc1707b6953)) to be made without prompting the user.
* When a CA issues a signed certificate, it is guaranteeing the identity of the organization that is providing the web pages to the browser.

Most of the software supporting SSL/TLS have a **list of CAs** whose certificates they automatically accept. If a browser encounters a certificate whose authorizing CA is not in the list, the browser asks the user to either accept or decline the connection. Also, other applications may generate an error message when using a self-signed certificate.


* [root certificates trusted by Chrome to authenticate HTTPS sites](https://chromium.googlesource.com/chromium/src/+/main/net/data/ssl/chrome_root_store/root_store.md)

The process of getting a certificate from a CA is fairly easy. A quick overview is as follows:

1. Create a private and public encryption key pair.
2. Create a certificate signing request based on the public key. The certificate request contains information about your server and the company hosting it.
3. Send the certificate request, along with documents proving your identity, to a CA. 
4. When the CA is satisfied that you are indeed who you claim to be, they send you a digital certificate.
5. Install this certificate on your secure server, and configure the appropriate applications to use the certificate.

-------------------------

## Generate a key

the first step is to generate a key.

If the certificate will be used by service daemons, such as Apache, Postfix, Dovecot, etc., a key without a passphrase is often appropriate. Not having a passphrase allows the services to start without manual intervention, usually the preferred way to start a daemon.

To generate the keys for the Certificate Signing Request (CSR) run the following command.

```
openssl genrsa -out server.key 2048
```

Display the information stored in an RSA private key file.

```
openssl rsa -text -in server.key
```

<details><summary>output</summary>

```
Private-Key: (2048 bit, 2 primes)
modulus:
    00:a4:c9:28:11:92:15:b8:a3:e0:e9:52:b7:76:ae:
    90:e2:ef:c8:38:dd:d3:bc:ae:1a:88:58:f5:1b:70:
    16:58:13:3f:47:1a:eb:99:61:01:3e:99:d7:b1:87:
    fc:4b:07:3d:fc:6f:7d:44:d5:05:ec:01:c5:60:37:
    d6:0b:80:f1:92:9f:30:eb:90:1a:76:7a:aa:6c:d5:
    7d:6b:cd:44:ba:a3:2b:46:24:83:46:75:8f:49:4c:
    a1:8a:cc:d6:be:61:be:30:ea:a8:fc:fc:4b:a8:9f:
    82:79:64:fd:bf:d8:62:bd:7c:41:ee:40:5e:24:d3:
    0d:24:27:d8:6d:2b:d8:b4:26:da:6c:55:b3:f3:17:
    b8:1d:c4:86:00:de:d7:ee:0b:a2:e2:aa:2e:16:4a:
    c9:b8:a9:13:70:93:55:fe:46:31:a5:75:71:a7:2b:
    1f:64:4c:63:94:06:74:cb:23:90:c0:19:a9:05:ba:
    da:60:7e:1a:c0:1d:db:7c:db:44:bf:3a:e3:d1:0c:
    29:39:3d:b4:7f:ed:be:26:3f:9b:6e:bc:a9:3b:fa:
    5f:dd:de:38:69:35:05:2a:3e:2c:16:c8:f5:fe:66:
    c6:3e:db:f3:b3:92:ba:40:8f:fd:71:31:d9:f0:de:
    5f:31:1f:c4:8e:40:6b:4f:25:cb:f0:77:c1:8f:95:
    a0:ad
publicExponent: 65537 (0x10001)
privateExponent:
    01:e1:a3:11:ba:49:81:b3:6b:4a:b6:ad:4e:0f:55:
    ab:a5:a1:b3:56:83:07:9d:34:43:d8:c2:29:a7:48:
    b6:06:38:3b:7b:58:f3:c6:1a:01:c9:37:5f:79:46:
    3d:e4:0e:06:df:0d:fe:d6:70:cc:1e:44:0e:e2:6c:
    50:f2:ce:af:46:1e:84:9d:ff:53:59:78:af:27:eb:
    d7:ea:7e:cd:a3:b5:c7:85:fc:b2:b5:fe:66:0f:98:
    2b:91:c5:a4:e4:50:4b:d6:2e:0a:3f:66:2c:bd:6f:
    7b:ab:d5:c2:d6:39:60:60:f6:0e:be:90:e4:9a:3d:
    44:eb:a8:8a:ac:8c:bb:97:ce:43:80:f2:84:07:5c:
    a7:80:1c:79:c3:c6:03:e0:3d:61:01:f4:1e:36:13:
    cc:a4:72:ed:59:b2:71:88:25:96:be:85:2f:24:72:
    58:2c:f2:f6:0e:bc:dd:b8:dd:86:dc:d7:4a:26:2d:
    49:0a:1b:ab:b7:48:9e:3c:b3:5a:e4:61:6e:0e:c1:
    38:6f:6d:a1:09:54:5c:89:82:85:99:c4:5e:e4:23:
    30:7d:d1:75:9c:e3:8e:dd:87:47:60:3c:ae:c2:c1:
    60:fc:01:ef:bb:12:58:f2:37:3d:d6:e7:10:65:1f:
    b8:f0:3e:08:32:12:bb:d9:84:f1:6c:d4:ec:66:15:
    19
prime1:
    00:bd:60:02:9d:cb:ed:e2:c6:30:8b:de:c0:f2:58:
    4f:ca:0a:70:20:a6:d9:e6:62:71:eb:2f:9b:46:c3:
    71:a5:3b:30:c0:57:3e:60:4d:9c:d1:d7:b6:ab:a3:
    f8:25:d1:ae:81:b0:28:27:74:63:bd:67:62:68:be:
    d3:cc:36:22:14:e2:1b:e2:2f:4a:e4:1b:ad:d9:80:
    9d:5c:6a:d7:94:82:15:c8:f7:2c:71:94:3e:62:76:
    78:4b:bd:0b:5a:d8:f6:c7:fb:1a:30:50:27:61:01:
    c6:4f:79:9e:01:06:c3:34:b7:b9:03:dd:92:c7:46:
    45:2b:f0:85:55:2f:40:ac:b9
prime2:
    00:de:c2:85:e2:ed:4c:ab:0c:e7:09:a8:3b:91:06:
    fa:48:ce:e0:1d:49:bd:59:cf:6a:89:ea:5d:ff:ed:
    38:94:a9:de:13:e0:42:74:76:4b:f6:51:ed:1b:5d:
    25:af:f6:c2:af:ef:07:d0:de:cb:db:e8:f4:cf:e1:
    6a:92:6b:97:cc:d0:f0:5a:79:b0:6b:21:f9:ca:85:
    01:14:fb:12:56:72:62:77:61:84:60:21:65:6d:7f:
    d3:2b:91:13:34:56:20:7c:42:15:c8:9c:1f:f7:a5:
    67:d9:e9:80:35:30:2d:c5:9c:0d:e4:e4:4d:de:39:
    33:d5:7a:14:58:9f:f7:61:95
exponent1:
    58:08:c3:ee:9b:18:91:2d:54:f0:10:b3:5d:75:94:
    51:f6:1c:3d:f1:92:a6:38:e9:80:4d:77:3f:a4:27:
    b6:8a:17:95:b2:78:fa:c7:d9:b8:eb:30:ae:05:e1:
    9b:a3:28:1e:7d:c7:8c:df:dc:65:f6:23:97:51:ee:
    9f:a6:22:9d:d6:a6:e3:b4:dc:79:c2:2c:45:4a:36:
    dc:f9:86:12:31:8e:f3:07:84:8f:a0:3c:88:05:4e:
    d2:d6:a4:ea:ac:a5:bc:3d:8c:e5:1c:bd:d1:a8:c3:
    89:ba:9d:ab:18:7b:b2:8c:1d:e4:20:22:d5:a4:63:
    0f:94:16:47:8d:59:e1:71
exponent2:
    20:eb:54:47:dd:d3:a7:af:87:71:18:e8:7c:9d:30:
    5d:94:1c:f0:97:16:21:70:92:89:01:16:95:1c:a4:
    70:eb:cd:82:d8:70:59:af:a5:b8:28:11:47:2a:f3:
    c7:d6:4a:9d:1f:50:e3:60:19:76:4d:2d:e8:8e:a2:
    66:32:fa:42:ed:59:a7:b5:36:0a:0f:02:50:18:69:
    b9:85:05:07:bb:6d:ab:c0:c0:84:48:4b:29:ec:6a:
    f3:94:43:e7:47:17:13:e5:dc:3c:42:3e:43:25:b1:
    7c:35:92:99:c9:9d:ea:07:0e:d2:95:9e:a0:49:89:
    cc:71:77:12:45:c9:94:25
coefficient:
    15:ea:33:e5:a8:58:58:3a:29:e9:4a:4b:33:55:52:
    4b:4e:20:f8:8f:cf:8c:a9:1c:66:f1:47:82:28:27:
    fb:55:f3:f4:06:4e:1f:3d:ea:23:62:0f:4b:4c:a8:
    66:55:26:be:41:fc:4a:92:49:03:d1:10:19:9e:d7:
    33:2b:6f:53:c2:c9:fe:b6:8c:b8:30:40:02:b9:e7:
    b5:51:58:1c:b1:42:44:f6:c0:d5:43:bd:4c:67:43:
    42:26:a8:a2:ad:b9:b9:07:23:03:8a:c7:8b:8e:cf:
    15:6b:7b:fc:2a:c2:95:8a:ac:e4:b1:71:4d:d6:e4:
    cf:74:1c:a8:f5:71:3f:b6
writing RSA key
-----BEGIN PRIVATE KEY-----
MIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQCkySgRkhW4o+Dp
Urd2rpDi78g43dO8rhqIWPUbcBZYEz9HGuuZYQE+mdexh/xLBz38b31E1QXsAcVg
N9YLgPGSnzDrkBp2eqps1X1rzUS6oytGJINGdY9JTKGKzNa+Yb4w6qj8/Euon4J5
ZP2/2GK9fEHuQF4k0w0kJ9htK9i0JtpsVbPzF7gdxIYA3tfuC6Liqi4WSsm4qRNw
k1X+RjGldXGnKx9kTGOUBnTLI5DAGakFutpgfhrAHdt820S/OuPRDCk5PbR/7b4m
P5tuvKk7+l/d3jhpNQUqPiwWyPX+ZsY+2/OzkrpAj/1xMdnw3l8xH8SOQGtPJcvw
d8GPlaCtAgMBAAECggEAAeGjEbpJgbNrSratTg9Vq6Whs1aDB500Q9jCKadItgY4
O3tY88YaAck3X3lGPeQOBt8N/tZwzB5EDuJsUPLOr0YehJ3/U1l4ryfr1+p+zaO1
x4X8srX+Zg+YK5HFpORQS9YuCj9mLL1ve6vVwtY5YGD2Dr6Q5Jo9ROuoiqyMu5fO
Q4DyhAdcp4AcecPGA+A9YQH0HjYTzKRy7VmycYgllr6FLyRyWCzy9g683bjdhtzX
SiYtSQobq7dInjyzWuRhbg7BOG9toQlUXImChZnEXuQjMH3RdZzjjt2HR2A8rsLB
YPwB77sSWPI3PdbnEGUfuPA+CDISu9mE8WzU7GYVGQKBgQC9YAKdy+3ixjCL3sDy
WE/KCnAgptnmYnHrL5tGw3GlOzDAVz5gTZzR17aro/gl0a6BsCgndGO9Z2JovtPM
NiIU4hviL0rkG63ZgJ1cateUghXI9yxxlD5idnhLvQta2PbH+xowUCdhAcZPeZ4B
BsM0t7kD3ZLHRkUr8IVVL0CsuQKBgQDewoXi7UyrDOcJqDuRBvpIzuAdSb1Zz2qJ
6l3/7TiUqd4T4EJ0dkv2Ue0bXSWv9sKv7wfQ3svb6PTP4WqSa5fM0PBaebBrIfnK
hQEU+xJWcmJ3YYRgIWVtf9MrkRM0ViB8QhXInB/3pWfZ6YA1MC3FnA3k5E3eOTPV
ehRYn/dhlQKBgFgIw+6bGJEtVPAQs111lFH2HD3xkqY46YBNdz+kJ7aKF5WyePrH
2bjrMK4F4ZujKB59x4zf3GX2I5dR7p+mIp3WpuO03HnCLEVKNtz5hhIxjvMHhI+g
PIgFTtLWpOqspbw9jOUcvdGow4m6nasYe7KMHeQgItWkYw+UFkeNWeFxAoGAIOtU
R93Tp6+HcRjofJ0wXZQc8JcWIXCSiQEWlRykcOvNgthwWa+luCgRRyrzx9ZKnR9Q
42AZdk0t6I6iZjL6Qu1Zp7U2Cg8CUBhpuYUFB7ttq8DAhEhLKexq85RD50cXE+Xc
PEI+QyWxfDWSmcmd6gcO0pWeoEmJzHF3EkXJlCUCgYAV6jPlqFhYOinpSkszVVJL
TiD4j8+MqRxm8UeCKCf7VfP0Bk4fPeojYg9LTKhmVSa+QfxKkkkD0RAZntczK29T
wsn+toy4MEACuee1UVgcsUJE9sDVQ71MZ0NCJqiirbm5ByMDiseLjs8Va3v8KsKV
iqzksXFN1uTPdByo9XE/tg==
-----END PRIVATE KEY-----
```

</details>

## Generating a Certificate Signing Request (CSR)

To create the CSR, run the following command.

```
openssl req -new -key server.key -out server.csr
```

Display the information stored in an CSR file.

```
openssl req -text -in server.csr
```

<details><summary>output</summary>

```
Certificate Request:
    Data:
        Version: 1 (0x0)
        Subject: C = US, ST = server, L = server, O = server, OU = server, CN = server.com, emailAddress = server@server.com
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
                Modulus:
                    00:a4:c9:28:11:92:15:b8:a3:e0:e9:52:b7:76:ae:
                    90:e2:ef:c8:38:dd:d3:bc:ae:1a:88:58:f5:1b:70:
                    16:58:13:3f:47:1a:eb:99:61:01:3e:99:d7:b1:87:
                    fc:4b:07:3d:fc:6f:7d:44:d5:05:ec:01:c5:60:37:
                    d6:0b:80:f1:92:9f:30:eb:90:1a:76:7a:aa:6c:d5:
                    7d:6b:cd:44:ba:a3:2b:46:24:83:46:75:8f:49:4c:
                    a1:8a:cc:d6:be:61:be:30:ea:a8:fc:fc:4b:a8:9f:
                    82:79:64:fd:bf:d8:62:bd:7c:41:ee:40:5e:24:d3:
                    0d:24:27:d8:6d:2b:d8:b4:26:da:6c:55:b3:f3:17:
                    b8:1d:c4:86:00:de:d7:ee:0b:a2:e2:aa:2e:16:4a:
                    c9:b8:a9:13:70:93:55:fe:46:31:a5:75:71:a7:2b:
                    1f:64:4c:63:94:06:74:cb:23:90:c0:19:a9:05:ba:
                    da:60:7e:1a:c0:1d:db:7c:db:44:bf:3a:e3:d1:0c:
                    29:39:3d:b4:7f:ed:be:26:3f:9b:6e:bc:a9:3b:fa:
                    5f:dd:de:38:69:35:05:2a:3e:2c:16:c8:f5:fe:66:
                    c6:3e:db:f3:b3:92:ba:40:8f:fd:71:31:d9:f0:de:
                    5f:31:1f:c4:8e:40:6b:4f:25:cb:f0:77:c1:8f:95:
                    a0:ad
                Exponent: 65537 (0x10001)
        Attributes:
            (none)
            Requested Extensions:
    Signature Algorithm: sha256WithRSAEncryption
    Signature Value:
        71:e5:17:92:1c:93:00:ef:bc:f9:29:f8:f1:24:72:e4:01:04:
        25:f9:2b:4d:b2:ce:c0:01:7d:76:f3:2f:1c:97:45:f9:86:c4:
        b4:b1:b1:9a:74:38:2a:90:04:e6:ba:0d:26:33:b4:bf:b6:72:
        5e:ee:c4:b2:f3:2c:94:e3:28:81:54:22:1e:06:3b:22:15:54:
        b8:10:1e:3d:aa:a5:f1:22:9a:d2:98:b0:80:5d:f9:41:c1:1b:
        3d:ae:57:2f:e0:6f:78:56:2c:4f:16:26:09:5d:c9:8e:7e:01:
        6d:f6:4f:09:bf:de:43:29:5c:09:cb:0c:b2:38:e4:66:83:12:
        e1:08:76:ab:67:f2:08:0a:57:5c:1a:5e:4c:d3:24:b0:4e:33:
        d1:fc:e8:37:6d:ee:86:24:72:b9:26:80:8c:a3:6c:26:d2:1d:
        36:2e:dc:fa:4b:5f:4d:8f:1b:ac:5f:30:a7:ad:49:e1:44:4b:
        9d:25:1c:7e:f5:8d:06:c5:69:2a:66:9f:c4:a7:ca:79:ff:72:
        a9:bd:92:ab:5a:54:78:d7:31:d8:ae:69:a0:f7:26:75:26:cd:
        0a:fb:65:28:ae:58:0e:40:80:08:18:b1:8a:2d:5b:df:55:fa:
        7d:17:ce:f1:90:1e:00:57:43:84:55:de:0b:50:5e:0f:40:db:
        a6:b8:33:00
-----BEGIN CERTIFICATE REQUEST-----
MIICzjCCAbYCAQAwgYgxCzAJBgNVBAYTAlVTMQ8wDQYDVQQIDAZzZXJ2ZXIxDzAN
BgNVBAcMBnNlcnZlcjEPMA0GA1UECgwGc2VydmVyMQ8wDQYDVQQLDAZzZXJ2ZXIx
EzARBgNVBAMMCnNlcnZlci5jb20xIDAeBgkqhkiG9w0BCQEWEXNlcnZlckBzZXJ2
ZXIuY29tMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApMkoEZIVuKPg
6VK3dq6Q4u/ION3TvK4aiFj1G3AWWBM/RxrrmWEBPpnXsYf8Swc9/G99RNUF7AHF
YDfWC4Dxkp8w65AadnqqbNV9a81EuqMrRiSDRnWPSUyhiszWvmG+MOqo/PxLqJ+C
eWT9v9hivXxB7kBeJNMNJCfYbSvYtCbabFWz8xe4HcSGAN7X7gui4qouFkrJuKkT
cJNV/kYxpXVxpysfZExjlAZ0yyOQwBmpBbraYH4awB3bfNtEvzrj0QwpOT20f+2+
Jj+bbrypO/pf3d44aTUFKj4sFsj1/mbGPtvzs5K6QI/9cTHZ8N5fMR/EjkBrTyXL
8HfBj5WgrQIDAQABoAAwDQYJKoZIhvcNAQELBQADggEBAHHlF5IckwDvvPkp+PEk
cuQBBCX5K02yzsABfXbzLxyXRfmGxLSxsZp0OCqQBOa6DSYztL+2cl7uxLLzLJTj
KIFUIh4GOyIVVLgQHj2qpfEimtKYsIBd+UHBGz2uVy/gb3hWLE8WJgldyY5+AW32
Twm/3kMpXAnLDLI45GaDEuEIdqtn8ggKV1waXkzTJLBOM9H86Ddt7oYkcrkmgIyj
bCbSHTYu3PpLX02PG6xfMKetSeFES50lHH71jQbFaSpmn8Snynn/cqm9kqtaVHjX
MdiuaaD3JnUmzQr7ZSiuWA5AgAgYsYotW99V+n0XzvGQHgBXQ4RV3gtQXg9A26a4
MwA=
-----END CERTIFICATE REQUEST-----
```

</details>

## Certification Authority

Using certificates signed by your own CA, allows the various services using the certificates to easily trust other services using certificates issued from the same CA.

First, create the directories to hold the CA certificate and related files:

```
sudo mkdir /etc/ssl/{CA,newcerts}
```

The CA needs a few additional files to operate, one to keep track of the last serial number used by the CA, each certificate must have a unique serial number, and another file to record which certificates have been issued:

```
sudo sh -c "echo '01' > /etc/ssl/CA/serial"
sudo touch /etc/ssl/CA/index.txt
```




```
openssl ca -in server.csr -config /etc/ssl/openssl.cnf -extfile v3.ext
```

* https://stackoverflow.com/questions/43665243/invalid-self-signed-ssl-cert-subject-alternative-name-missing/43665244#43665244
* https://stackoverflow.com/questions/13127352/how-to-check-subject-alternative-names-for-a-ssl-tls-certificate
* verification: https://kaede.jp/2022/07/%E3%80%90openssl%E3%80%91%E8%A8%BC%E6%98%8E%E6%9B%B8%E3%81%AE%E6%A4%9C%E8%A8%BC%E6%96%B9%E6%B3%95/

## apache config

* /etc/apache2/sites-available/default-ssl.conf
  * SSLCertificateFile    /etc/ssl/newcerts/01.pem	
  * SSLCertificateKeyFile /etc/ssl/private/server.key
* /etc/apache2/sites-available/000-default.conf
  * ServerName server
* Validate 
```
$ sudo a2enmod ssl
$ sudo a2enmod headers
$ sudo a2enconf ssl-params
$ sudo a2ensite default-ssl
```

* https://www.arubacloud.com/tutorial/how-to-enable-https-protocol-with-apache-2-on-ubuntu-20-04.aspx

## Client(macbook)

Download: /etc/ssl/certs/cacert.pem

Set Certificates in Keychain Access

<img width="989" alt="image" src="https://github.com/toge510/homelab/assets/38236031/5d25cd22-db0f-4004-a4b8-8e4f7ad1346b">

