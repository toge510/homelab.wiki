## Configuring Apache to Use TLS

Enable `mod_ssl`

```
sudo a2enmod ssl
```

```
sudo systemctl reload apache2
```

Copy `/etc/apache2/sites-available/default-ssl.conf` to `/etc/apache2/sites-available/ssl.conf`,  


Edit `/etc/apache2/sites-available/ssl.conf`.

```
SSLCertificateFile    /etc/ssl/newcerts/01.pem	
SSLCertificateKeyFile /etc/ssl/private/server.key
```

Enable `ssl.conf`

```
sudo a2ensite default-ssl
```

Test for configuration errors.

```
sudo apache2ctl configtest
```

```
sudo systemctl reload apache2
```

Test

```
 sudo curl https://server.com --cacert /etc/ssl/certs/cacert.pem
```
*Need to set `<IP ADDRESS or localhost> server.com` in `/etc/hosts`

If not specify `cacert`, curl will use `/etc/ssl/certs/ca-certificates.crt` as a default. You can check the detailed with `-v` option.

## Access Server on Google chrome browser

Assume that the client side with the browser is macbook.

Download: `/etc/ssl/certs/cacert.pem` on the local of macbook.
and set the ca certificates in Keychain Access.

<div align="center">
<img width="989" alt="image" src="https://github.com/toge510/homelab/assets/38236031/dc9cdee4-cd4b-4ec3-9d40-d915795dda21">
</div>

Access the browser with `https://server.com`.

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/ba914315-3922-4845-b2b8-ca3db681c0d9">
</div>

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/fe239aef-ce13-41f1-a749-c90bcebeba97"　width=300><img src="https://github.com/toge510/homelab/assets/38236031/9af6a5b8-c195-4261-9617-de379a7f97e4"　width=300>
</div>

## Google chrome dev tools 

It's useful to check error.

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/9174c969-e718-4b40-a5f8-b7fa5630f4a7">
</div>

## _References_

* [How To Create a Self-Signed SSL Certificate for Apache in Ubuntu 22.04](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-22-04)
* [How to enable HTTPS protocol with Apache 2 on Ubuntu 20.04](https://www.arubacloud.com/tutorial/how-to-enable-https-protocol-with-apache-2-on-ubuntu-20-04.aspx)