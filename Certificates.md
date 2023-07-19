* https://ubuntu.com/server/docs/security-certificates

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

memo

* [ ] ca証明書内容とserver証明書内容の関係、全く違ってもいいのか
* [ ] pem,crtなどの形式の違い
* [ ] apache設定ファイル全般, /etc/内のファイルの意味
* [ ] opensslコマンド

