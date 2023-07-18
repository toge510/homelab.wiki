TLS (Transport Layer Security) is a protocol that provides encryption and secure communication over the internet. 

## How the browser works for the server authentivation

In the context of browser server authentication, TLS ensures the security of communication through the following steps:

* Browser: Google Chrome
* Sever: ubuntu.com

### The Server sends a certificate to the browser.

When a browser attempts to connect to a server, the server sends a certificate to the browser.

![Screenshot 2023-07-18 at 19 07 07](https://github.com/toge510/homelab/assets/38236031/dbcf96c5-0f62-4463-9fa3-6c7e06a7840c)

![image](https://github.com/toge510/homelab/assets/38236031/15016262-f4e3-4a13-9e39-2c1ce1872677)

### The browser checks the certificate

The browser has a list of trusted root certificates, which includes the public keys of trusted CAs.　With it, the browser checks if the certificate issuer is a trusted Certificate Authority. 

![image](https://github.com/toge510/homelab/assets/38236031/c2caf9fd-df33-48f5-95f7-73e653d02bc4)

![image](https://github.com/toge510/homelab/assets/38236031/6f221c9d-2e33-40be-885c-b09e82725988)

[root certificates trusted by Chrome to authenticate HTTPS sites](https://chromium.googlesource.com/chromium/src/+/main/net/data/ssl/chrome_root_store/root_store.md)

![image](https://github.com/toge510/homelab/assets/38236031/a1938045-5a3e-4dcf-9a12-e09c6998b9c4)

After this server authentication,  
the browser uses the public key within the certificate to generate a session key, a shared secret cryptographic key. This enables encrypted communication between the browser and the server. Encrypted communication is established, and secure data exchange occurs between the browser and the server.

## Openssl commands

We can do like the above steps with the openssl commands.

### Establish a connection to `ubuntu.com` over HTTPS (HTTP Secure) using the SSL/TLS protocol.

We can see **Server certificate**.

* `openssl s_client -connect ubuntu.com:443`

```
goto@homelab:~$ openssl s_client -connect ubuntu.com:443
CONNECTED(00000003)
depth=2 C = US, O = Internet Security Research Group, CN = ISRG Root X1
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = R3
verify return:1
depth=0 CN = ubuntu.com
verify return:1
---
Certificate chain
 0 s:CN = ubuntu.com
   i:C = US, O = Let's Encrypt, CN = R3
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: May 18 09:45:35 2023 GMT; NotAfter: Aug 16 09:45:34 2023 GMT
 1 s:C = US, O = Let's Encrypt, CN = R3
   i:C = US, O = Internet Security Research Group, CN = ISRG Root X1
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Sep  4 00:00:00 2020 GMT; NotAfter: Sep 15 16:00:00 2025 GMT
 2 s:C = US, O = Internet Security Research Group, CN = ISRG Root X1
   i:O = Digital Signature Trust Co., CN = DST Root CA X3
   a:PKEY: rsaEncryption, 4096 (bit); sigalg: RSA-SHA256
   v:NotBefore: Jan 20 19:14:03 2021 GMT; NotAfter: Sep 30 18:14:03 2024 GMT
---
Server certificate
-----BEGIN CERTIFICATE-----
MIIFKjCCBBKgAwIBAgISA37QV0XpD1ugJyRIrQjQIBNHMA0GCSqGSIb3DQEBCwUA
MDIxCzAJBgNVBAYTAlVTMRYwFAYDVQQKEw1MZXQncyBFbmNyeXB0MQswCQYDVQQD
EwJSMzAeFw0yMzA1MTgwOTQ1MzVaFw0yMzA4MTYwOTQ1MzRaMBUxEzARBgNVBAMT
CnVidW50dS5jb20wggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCY8zxQ
HdM1twr+Rqxg6o5AAigpXYrxZBVIYD5DrxT6G+yFDNdDLf0zA1LWRlkQT+TcGrKB
dUlACL0G7+e4WAxRo/FYsFOHi0g5ZPUjXy9NNY6bn6knKVbLVIfMoWZLhWEmRfyu
5No7Ms/YM/yea67ApG6koYrWS+d2GjL4Ll+5wKYqLg8bLiTdIVFy1kbpOJq+jZxb
qRjVGS0Twxce+X2gNVFJOI7K7OpQbcJk6GmEdIJfIu6V3xtnzhLwL47D2Nys1rbW
yFVtYwTAjC3iOcaxcGwVH3A6os/hQkYCXuMD+lHrrV9yk8T2dIC0ApjS6QvKDnJJ
r7woA4f/rZUohfXBAgMBAAGjggJVMIICUTAOBgNVHQ8BAf8EBAMCBaAwHQYDVR0l
BBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMAwGA1UdEwEB/wQCMAAwHQYDVR0OBBYE
FKipBqNcZDZVgci0Fjx1wTH9dnz1MB8GA1UdIwQYMBaAFBQusxe3WFbLrlAJQOYf
r52LFMLGMFUGCCsGAQUFBwEBBEkwRzAhBggrBgEFBQcwAYYVaHR0cDovL3IzLm8u
bGVuY3Iub3JnMCIGCCsGAQUFBzAChhZodHRwOi8vcjMuaS5sZW5jci5vcmcvMCUG
A1UdEQQeMByCCnVidW50dS5jb22CDnd3dy51YnVudHUuY29tMEwGA1UdIARFMEMw
CAYGZ4EMAQIBMDcGCysGAQQBgt8TAQEBMCgwJgYIKwYBBQUHAgEWGmh0dHA6Ly9j
cHMubGV0c2VuY3J5cHQub3JnMIIBBAYKKwYBBAHWeQIEAgSB9QSB8gDwAHUAejKM
VNi3LbYg6jjgUh7phBZwMhOFTTvSK8E6V6NS61IAAAGILncUngAABAMARjBEAiBZ
wcYniqzzG4zCtF6wIbj21a5/t9uLx8wh03iFCbI0JQIgWRrVDLUKyPQ8+dLX73Yv
tkX4Y4OWpvdejmQQLwSfuuUAdwDoPtDaPvUGNTLnVyi8iWvJA9PL0RFr7Otp4Xd9
bQa9bgAAAYgudxSOAAAEAwBIMEYCIQCAkvUzqn6XsWqRS3tYo6lbdAgMMkZDg8RC
MVOeuK/LmAIhAKACiLVmDyBn6PfxYM0GOsFx6snXrRHAgEVD7cXkb4B7MA0GCSqG
SIb3DQEBCwUAA4IBAQAyG5m679vG3gJCKf+ZcI9Ne3MZSJqDXYQkcmeP2COPntUA
DaOB222NMjivM6ZiK/qr4r4eBva8QIqiisNeFouP3/qrthPpSy647goR/c+//2/P
CYEQ3FSxqGcjzN6df37vq5K8YNnXoeV2ev1WxhCVhIjeMU7tWal5qoGVRWXaoMGQ
Srd6t2ZFhD3SL5yGCVbCzpVrmvLNVq7cDfVGKvLmD75CbseL8lYUxD/ka0wX7eCa
myUKBMCqzm7PO7nytMZNGW9BGqV5IODQRteIj8irkIoOtBPVJiRilImGbFyrZ7Iw
S+9Gib2wK9b0Ul86s0vqxcNQ5Tf/lnui3Fgb898R
-----END CERTIFICATE-----
subject=CN = ubuntu.com
issuer=C = US, O = Let's Encrypt, CN = R3
---
No client certificate CA names sent
Peer signing digest: SHA256
Peer signature type: RSA-PSS
Server Temp Key: X25519, 253 bits
---
SSL handshake has read 4582 bytes and written 392 bytes
Verification: OK
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Server public key is 2048 bit
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 0 (ok)
---
---
Post-Handshake New Session Ticket arrived:
SSL-Session:
    Protocol  : TLSv1.3
    Cipher    : TLS_AES_256_GCM_SHA384
    Session-ID: AD0217505B46625D23AE4E0E652B79C6D1013CC0AFA88DF07D73B8666D7C3AA9
    Session-ID-ctx: 
    Resumption PSK: 7ECC724D694F42F4DA97D66CC764AF35A0E6E4BD8E95A0BE642FC6B5301B4B7E613CC260E997E5412C386B0C70DC3C25
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 7200 (seconds)
    TLS session ticket:
    0000 - 6c 3b 3b c4 af da b5 3d-d8 24 0a cf db 04 25 f9   l;;....=.$....%.
    0010 - 07 57 de 76 15 04 46 5b-c0 ae ca 4c f5 1d 8c 86   .W.v..F[...L....
    0020 - da 53 7c 37 ab fe 41 b9-7f c2 63 a1 6c 7f 8d c2   .S|7..A...c.l...
    0030 - 83 9a 24 1b 95 55 5a 10-e7 94 f8 7e e8 91 e5 c0   ..$..UZ....~....
    0040 - 03 c4 03 53 63 80 41 59-8f f2 a1 31 59 4f e6 74   ...Sc.AY...1YO.t
    0050 - 8d 37 5b fd c2 b1 0d e8-02 76 2e 0d 5b 40 e3 dd   .7[......v..[@..
    0060 - 2d ce 38 1d 9f 08 2f 96-9f 36 05 3c 9f e3 6d 1c   -.8.../..6.<..m.
    0070 - 5e b2 a0 14 36 c4 54 17-e2 45 7f 94 bb 8a 84 53   ^...6.T..E.....S
    0080 - ca 4b 05 21 1f f1 7d 42-ed 1b 43 e5 f4 3e 21 4d   .K.!..}B..C..>!M
    0090 - e4 bb e8 f1 0f 54 55 c0-89 ae 40 e8 4c 68 92 9c   .....TU...@.Lh..
    00a0 - 48 28 b5 1c 60 d9 26 40-44 dc 1f ad 58 9f 26 95   H(..`.&@D...X.&.
    00b0 - f6 0b b2 b1 0a 51 d1 52-e3 a4 87 e7 8d 33 fc 0f   .....Q.R.....3..
    00c0 - dc ac 77 4a b2 a2 36 d1-a7 d5 79 d4 c2 c4 98 6b   ..wJ..6...y....k
    00d0 - 08 58 ec ba 68 8d a4 db-57 66 89 2b 1b be a9 7e   .X..h...Wf.+...~

    Start Time: 1689675692
    Timeout   : 7200 (sec)
    Verify return code: 0 (ok)
    Extended master secret: no
    Max Early Data: 0
---
read R BLOCK
---
Post-Handshake New Session Ticket arrived:
SSL-Session:
    Protocol  : TLSv1.3
    Cipher    : TLS_AES_256_GCM_SHA384
    Session-ID: 3FCDB0386237CFD95E2EC53832ADC88228164941A6499C9213BE49056A6495C5
    Session-ID-ctx: 
    Resumption PSK: A27CCA2FB7845D32E25CA67919249B81FE629131A2853A9C621E477319D42D5B29D3B2E63C56D47BE72A3FA68B0054CB
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 7200 (seconds)
    TLS session ticket:
    0000 - 6c 3b 3b c4 af da b5 3d-d8 24 0a cf db 04 25 f9   l;;....=.$....%.
    0010 - 18 e8 d5 ae 4e cb af 0e-56 a6 1c 1b 16 66 c7 c2   ....N...V....f..
    0020 - 80 cf 4c 69 9f 09 35 70-46 4d 26 50 16 de 5a c3   ..Li..5pFM&P..Z.
    0030 - b1 51 34 cf 1f db e8 96-59 ec 74 d2 ca 4d 14 66   .Q4.....Y.t..M.f
    0040 - 63 eb b4 1e f8 e8 e6 8f-3e 46 f7 8c 31 5c b6 5d   c.......>F..1\.]
    0050 - 26 1c 06 7f 49 81 3e 11-05 17 ba 06 c3 11 44 c4   &...I.>.......D.
    0060 - d0 ae d1 d2 1e 08 09 04-03 33 ee 18 c7 5f e5 43   .........3..._.C
    0070 - 6a c2 41 ca a2 92 0c 44-86 a3 60 ce 07 15 b7 83   j.A....D..`.....
    0080 - 20 96 d5 18 48 6d 0f f7-e7 58 08 3d 42 bc fa 12    ...Hm...X.=B...
    0090 - 7b 6b 70 f9 f1 60 e0 83-7d 2f d9 98 74 9c fe b5   {kp..`..}/..t...
    00a0 - 99 85 28 0d ce 26 f3 01-5e 8c 08 f6 96 cc 6a ce   ..(..&..^.....j.
    00b0 - e3 77 a1 42 f8 16 5a 28-d6 e8 e2 b7 b0 50 92 04   .w.B..Z(.....P..
    00c0 - 69 c6 f6 d9 da 83 da 4b-8e 08 02 fa e0 96 74 fb   i......K......t.
    00d0 - 02 30 db 23 07 f9 e6 f5-50 20 e1 97 52 9b ac 49   .0.#....P ..R..I

    Start Time: 1689675692
    Timeout   : 7200 (sec)
    Verify return code: 0 (ok)
    Extended master secret: no
    Max Early Data: 0
---
read R BLOCK
```

### Check the server certificate with the root CA certificate

* Save the server certificate as `server.crt`
* Find the root CA certificate at https://www.e2encrypted.com/certs/cabd2a79a1076a31f21d253635cb039d4329a5e8/.