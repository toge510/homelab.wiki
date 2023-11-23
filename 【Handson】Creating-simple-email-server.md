![Untitled-2023-07-29-1354](https://github.com/toge510/homelab/assets/38236031/0bf626c2-bf47-42ed-a69c-b026aa413241)

## 準備

### dev1

`/etc/hosts`

```
192.168.11.11 mailtest1.test
192.168.11.12 mailtest2.test
```

Add user1

```
useradd user1
passwd user1
```

`/etc/postfix/main.cf`

```
myhostname = dev1.mailtest1.test
mydomain = mailtest1.test
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
home_mailbox = Maildir/

masquerade_domains = mailtest1.test
smtp_host_lookup = native
```

`postfix check`

`systemctl restart postfix`

```
[root@dev1 ~]# sendmail user1@mailtest1.test
To:user1@mailtest1.test
From:user1@mailtest1.test
Subject:test
test
.
```

```
[root@dev1 ~]# cat /home/user1/Maildir/new/1700727973.V801I200005bM117146.dev1 
Return-Path: <root@dev1.mailtest1.test>
X-Original-To: user1@mailtest1.test
Delivered-To: user1@mailtest1.test
Received: by dev1.mailtest1.test (Postfix, from userid 0)
	id 18E8D400A4FE; Thu, 23 Nov 2023 08:26:13 +0000 (UTC)
To:user1@mailtest1.test
From:user1@mailtest1.test
Subject:test
Message-Id: <20231123082613.18E8D400A4FE@dev1.mailtest1.test>
Date: Thu, 23 Nov 2023 08:25:40 +0000 (UTC)

test
```

### dev2

`/etc/hosts`

```
192.168.11.11 mailtest1.test
192.168.11.12 mailtest2.test
```

Add user2

```
useradd user2
passwd user2
```

`/etc/postfix/main.cf`

```
myhostname = dev2.mailtest2.test
mydomain = mailtest1.test
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
home_mailbox = Maildir/

masquerade_domains = mailtest2.test
smtp_host_lookup = native
```

`postfix check`

`systemctl restart postfix`

```
[root@dev2 ~]# sendmail user2@example2.com
To:user2@example2.com
From:user2@example2.com
Subject:test
test
.
```

```
su - user2
```

```
[root@dev2 ~]# cat /home/user2/Maildir/new/1700728256.V801I2000058M158017.dev2\:2\, 
Return-Path: <root@dev2.mailtest2.test>
X-Original-To: user2@mailtest2.test
Delivered-To: user2@mailtest2.test
Received: by dev2.mailtest2.test (Postfix, from userid 0)
	id 23C0A4074793; Thu, 23 Nov 2023 08:30:56 +0000 (UTC)
To:user2@mailtest2.test
From:user2@mailtest2.test
Subject:test
Message-Id: <20231123083056.23C0A4074793@dev2.mailtest2.test>
Date: Thu, 23 Nov 2023 08:30:23 +0000 (UTC)

test
```

## Email from user1@mailtest1.test to user2@mailtest2.test

In dev1

```
[root@dev1 ~]# sendmail user2@mailtest2.test
To:user2@mailtest2.test
From:user1@mailtest1.test
Subject:test
1 to 2
.
```

In dev2

```
[root@dev2 ~]# cat /home/user2/Maildir/new/1700729177.V801I2000054M290089.dev2\:2\,S 
Return-Path: <root@mailtest1.test>
X-Original-To: user2@mailtest2.test
Delivered-To: user2@mailtest2.test
Received: from dev1.mailtest1.test (mailtest1.test [192.168.11.11])
	by dev2.mailtest2.test (Postfix) with ESMTP id 44E154074793
	for <user2@mailtest2.test>; Thu, 23 Nov 2023 08:46:17 +0000 (UTC)
Received: by dev1.mailtest1.test (Postfix, from userid 0)
	id 3CE6B400A04F; Thu, 23 Nov 2023 08:46:17 +0000 (UTC)
To:user2@mailtest2.test
From:user1@mailtest1.test
Subject:test
Message-Id: <20231123084617.3CE6B400A04F@dev1.mailtest1.test>
Date: Thu, 23 Nov 2023 08:45:58 +0000 (UTC)

1 to 2
```

既読、new,cur

## Log

`/var/log/maillog`

## dovecot

`/etc/dovecot/dovecot.conf`

```
protocols = imap pop3
listen = *, ::
```

`/etc/dovecot/conf.d/10-mail.conf`

```
mail_location = maildir:~/Maildir
```

`/etc/dovecot/conf.d/10-auth.conf `

```
/etc/dovecot/conf.d/10-auth.conf 
```

` /etc/dovecot/conf.d/10-ssl.conf`

```
ssl = no
```

`systemctl restart dovecot.service`

```
[user2@dev2 ~]$ telnet localhost 110
Trying ::1...
Connected to localhost.
Escape character is '^]'.
+OK Dovecot ready.
user user2
+OK
pass user2
+OK Logged in.
list
+OK 5 messages:
1 393
2 616
3 749
4 621
5 611
.
quit
```

## メーラ ThunderBirdの設定

| header | header | header |
| ------ | ------ | ------ |
|    <img src="https://github.com/toge510/homelab/assets/38236031/80c1aa6b-c091-4830-9e2d-675177923ffc" width=400>    |    <img src="https://github.com/toge510/homelab/assets/38236031/fe5d525c-9809-4141-8407-464fcd66e193" width=400>    |    <img src="https://github.com/toge510/homelab/assets/38236031/5dc0977b-658f-4a9c-acdb-43a6bc4f232a" width=400>    |
|    <img src="https://github.com/toge510/homelab/assets/38236031/96a61089-c04e-469a-ac9f-08f04e5c42cf" width=400>    |    <img src="https://github.com/toge510/homelab/assets/38236031/b8698875-1f00-443d-8748-c773b88956fc" width=400>    |    <img src="https://github.com/toge510/homelab/assets/38236031/7d727fd8-2196-4c14-ac43-e6a2aa784c21" width=400>    |

## 参考

* [SMTPサーバとPOPサーバの実験を交えた詳解](https://qiita.com/d-ebi/items/0809dd1aaed763b7eb66)
* [【LPIC 202】メールサーバを構築して実際にメールの送受信を行ってみよう](https://www.youtube.com/watch?v=6us7_zWad58&t=3400s&ab_channel=%E3%80%90%E5%85%AC%E5%BC%8F%E3%80%91LinuxProfessionalInstitute%E6%97%A5%E6%9C%AC%E6%94%AF%E9%83%A8LPI)
* [メールサーバー](https://zenn.dev/uchidaryo/books/ubuntu-2204-server-book/viewer/postfix-dovecot)

## メモ

* example.comが存在するため、そのドメインを/etc/hostsの前にDNSに探しにいったっぽい。。。よくわからない