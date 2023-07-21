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

## Generating a Certificate Signing Request (CSR)

## Certification Authority

signing certificates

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

