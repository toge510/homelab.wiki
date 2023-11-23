## Eメール・アーキテクチャ

### メールを作成して相手に届くまでの一般的な流れ

![image](https://github.com/toge510/homelab/assets/38236031/7c3ac2c1-22bb-4dd9-9710-9f21a769a5df)

### プロトコル

* Simple Mail Transfer Protocol (SMTP): メールを送信するためのインターネット標準プロトコル。
* Post Office Protocol (POP): メールを取得するためのインターネット標準プロトコル。
* Internet Message Access Protocol　(IMAP): メールを取得するためのインターネット標準プロトコル。

### 各コンポーネント

* MUA(Mail User Agent)
  * ユーザーがメールを作成、表示、送信、受信をする（⚠️送受信はMUA-MTA間）
  * 個人PC内などにあるメールクライアントソフトウェア（メーラー）のこと
  * 例) Outlook、Thunderbird
* MTA（Mail Transfer Agent）
  * メールの送信、受信をする（⚠️送受信はMUA-MTA間と、MTA-MTA間）
  * 送受信はSMTPを使用するため、MTAが動くサーバーはSMTPサーバーと呼ばれる。
  * 例) Postfix、Sendmail
* MDA(Mail Delivery Agent)
  * メールを保存する、また、宛先ユーザーのMessage storeに配送して保管する。
  * 例) ⚠️ Postfix, Devecotがこの機能を持つ。または、procmailなど。
* Message store
  * メールが保管されるローカルシステムやサーバー。
  * 例） Mbox,Maidir,/var/mail/spool/usernameのディレクトリに保管されたりする。
* POP/IMAP Server
  * MUAからのリクエストに対して、Message storeからメールを取り出し、MUAに返すサーバー。
  * 例） Dovecot
  
### 理解へのメモ

* MTAが動くSMTPサーバーは、送信用という説明をネットでよく見かけたが、これは正確には正しくない。受信もする。
* SMTPサーバーだけでも、サーバー間でのメールのやり取りは可能ではある。
* ユーザーは、SMTPサーバー（正確には、Messageストア）にアクセスして、メールを読めば良い。<= そういう時代もあったらしい。
* しかし、いちいち見にいくのは大変。。。
* そこで、POP/IMAPのような、ユーザーからのリクエストに対して、メールを返すプロトコルやソフトウェアが誕生したらしい
* ユーザーは、自分のPCのクライアントメールソフトウェアから、POP/IMAPサーバーにリクエストを送り、メールを読むことができる。Yeeeh!😀

### 参考リンク

* [Book: Postfix: The definitive Guide](https://mdex-nn.ru/uploads/postfix-the-definitive-guide.pdf)
* [IBM: メール・サーバー・アーキテクチャーの概要](https://www.ibm.com/docs/ja/linux-on-systems?topic=linuxonibm/liaaz/mailflow.html)

## シンプルメールサーバー構築ハンズオン

### dev1

`/etc/hosts`

```
192.168.11.11 dev1.example1.com
192.168.11.12 dev2.example2.com
```

Add user1

```
useradd user1
passwd user1
```

`/etc/postfix/main.cf`

```
myhostname = dev1.example1.com
mydomain = example1.com
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
home_mailbox = Maildir/

masquerade_domains = example1.com
smtp_host_lookup = native
```

`postfix check`

`systemctl restart postfix`

```
[root@dev1 ~]# sendmail user1@example1.com
To:user1@example1.com
From:user1@example1.com
Subject:test
test
```

```
su - user1
```

```
[user1@dev1 ~]$ cat Maildir/new/1700716479.V801I200005cM793328.dev1 
Return-Path: <root@example1.com>
X-Original-To: user1@example1.com
Delivered-To: user1@example1.com
Received: by dev1.example1.com (Postfix, from userid 0)
	id BE983400A4CA; Thu, 23 Nov 2023 05:14:39 +0000 (UTC)
To:user1@example1.com
From:user1@example1.com
Subject:test
Message-Id: <20231123051439.BE983400A4CA@dev1.example1.com>
Date: Thu, 23 Nov 2023 05:13:46 +0000 (UTC)

test
```

### dev2

`/etc/hosts`

```
192.168.11.11 dev1.example1.com
192.168.11.12 dev2.example2.com
```

Add user2

```
useradd user2
passwd user2
```

`/etc/postfix/main.cf`

```
myhostname = dev2.example2.com
mydomain = example2.com
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
home_mailbox = Maildir/

masquerade_domains = example2.com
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
[user2@dev2 ~]$ cat Maildir/new/1700716848.V801I2000063M651878.dev2 
Return-Path: <root@example2.com>
X-Original-To: user2@example2.com
Delivered-To: user2@example2.com
Received: by dev2.example2.com (Postfix, from userid 0)
	id 9B656400A4D6; Thu, 23 Nov 2023 05:20:48 +0000 (UTC)
To:user2@example2.com
From:user2@example2.com
Subject:test
Message-Id: <20231123052048.9B656400A4D6@dev2.example2.com>
Date: Thu, 23 Nov 2023 05:20:18 +0000 (UTC)

test
```

## Email from user1@example1.com to user2@example2.com

In dev1

```
[root@dev1 ~]# sendmail user2@dev2.example2.com
To:user2@dev2.example2.com
From:user1@dev1.example2.com
Subject:test
1 to 2
```

In dev2

```
[root@dev2 ~]# cat /home/user2/Maildir/new/1700718392.V801I2000065M123502.dev2 
Return-Path: <root@example1.com>
X-Original-To: user2@dev2.example2.com
Delivered-To: user2@dev2.example2.com
Received: from dev1.example1.com (dev1.example1.com [192.168.11.11])
	by dev2.example2.com (Postfix) with ESMTP id 1C13C400A4D8
	for <user2@dev2.example2.com>; Thu, 23 Nov 2023 05:46:32 +0000 (UTC)
Received: by dev1.example1.com (Postfix, from userid 0)
	id 0DEC4400A4F3; Thu, 23 Nov 2023 05:46:32 +0000 (UTC)
To:user2@dev2.example2.com
From:user1@dev1.example2.com
Subject:test
Message-Id: <20231123054632.0DEC4400A4F3@dev1.example1.com>
Date: Thu, 23 Nov 2023 05:46:01 +0000 (UTC)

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


**example.comが存在するため、そのドメインを/etc/hostsの前にDNSに探しにいったっぽい。。。よくわからない**