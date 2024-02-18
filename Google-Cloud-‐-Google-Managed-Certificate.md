* https://cloud.google.com/certificate-manager/docs/deploy-google-managed-dns-auth?hl=ja
* https://belonginc.dev/members/ttyfky/posts/leverage-certificate-manager-in-cloud-run
* https://blog.g-gen.co.jp/entry/google-managed-cert-with-dns-auth

toge510test.site

![image](https://github.com/toge510/homelab/assets/38236031/d64360bb-ae23-4444-a823-be4a6f082eaf)

### DNS 認証を作成する

```
gcloud certificate-manager dns-authorizations create my-dns-auth \
   --domain="toge510test.site"
```

```
Create request issued for: [my-dns-auth]
Waiting for operation [projects/dev-414608/locations/global/operations/operation-1708160960242-611903741215c-65e8986e-6d3da2a2] to complete...done.                                
Created dnsAuthorization [my-dns-auth].
```

```
gcloud certificate-manager dns-authorizations describe my-dns-auth
```

```
createTime: '2024-02-17T09:09:20.335192640Z'
dnsResourceRecord:
  data: b1384......
  name: _acme-challenge.toge510test.site.
  type: CNAME
domain: toge510test.site
name: projects/dev-414608/locations/global/dnsAuthorizations/my-dns-auth
type: FIXED_RECORD
updateTime: '2024-02-17T09:09:20.746767568Z'
```

### DNS 構成に CNAME レコードを追加する

```
gcloud dns record-sets transaction start --zone="toge510test-site"
```
```
Transaction started [transaction.yaml].
```
```
gcloud dns record-sets transaction add b1384..... \
  --name="_acme-challenge.toge510test.site." \
  --ttl="30" \
  --type="CNAME" \
  --zone="toge510test-site"
```
```
Record addition appended to transaction at [transaction.yaml].
```
```
gcloud dns record-sets transaction execute --zone="toge510test-site"
```

```
Executed transaction [transaction.yaml] for managed-zone [toge510test-site].
Created [https://dns.googleapis.com/dns/v1/projects/dev-414608/managedZones/toge510test-site/changes/1].
ID: 1
START_TIME: 2024-02-17T11:31:04.774Z
STATUS: pending
```

### DNS 認証を参照する Google マネージド証明書を作成する

グローバル外部アプリケーション ロードバランサ、従来のアプリケーション ロードバランサ、またはグローバル外部プロキシ ネットワーク ロードバランサの場合:

https://cloud.google.com/certificate-manager/docs/how-it-works?hl=ja#wildcard-domain-names

```
gcloud certificate-manager certificates create wildcard-toge510test-site \
   --domains="*.toge510test.site,toge510test.site" \
   --dns-authorizations=my-dns-auth
```

```
Create request issued for: [wildcard-toge510test-site]
Waiting for operation [projects/dev-414608/locations/global/operations/operation-1708169963675-611924fe69d9d-a1e1da26-c984c6f3] to complete...done.                                                                                             
Created certificate [wildcard-toge510test-site].
```

### 証明書が有効であることを確認する

```
gcloud certificate-manager certificates describe wildcard-toge510test-site
```
```
createTime: '2024-02-17T11:39:23.813476277Z'
managed:
  authorizationAttemptInfo:
  - domain: '*.toge510test.site'
    state: AUTHORIZING
  - domain: toge510test.site
    state: AUTHORIZING
  dnsAuthorizations:
  - projects/329057445976/locations/global/dnsAuthorizations/my-dns-auth
  domains:
  - '*.toge510test.site'
  - toge510test.site
  state: PROVISIONING
name: projects/dev-414608/locations/global/certificates/wildcard-toge510test-site
sanDnsnames:
- '*.toge510test.site'
- toge510test.site
updateTime: '2024-02-17T11:39:24.346950504Z'
```

数分後

```
createTime: '2024-02-17T11:39:23.813476277Z'
expireTime: '2024-05-17T11:39:27Z'
managed:
  authorizationAttemptInfo:
  - domain: '*.toge510test.site'
    state: AUTHORIZED
  - domain: toge510test.site
    state: AUTHORIZED
  dnsAuthorizations:
  - projects/329057445976/locations/global/dnsAuthorizations/my-dns-auth
  domains:
  - '*.toge510test.site'
  - toge510test.site
  state: ACTIVE
name: projects/dev-414608/locations/global/certificates/wildcard-toge510test-site
pemCertificate: |
  -----BEGIN CERTIFICATE-----
  MIIFe.....
  -----END CERTIFICATE-----
  -----BEGIN CERTIFICATE-----
  MIIFj....
  -----END CERTIFICATE-----
  -----BEGIN CERTIFICATE-----
  MIIFYj...
  -----END CERTIFICATE-----
sanDnsnames:
- '*.toge510test.site'
- toge510test.site
```

![image](https://github.com/toge510/homelab/assets/38236031/e544bc80-c486-461a-8d28-9055013598dd)

## 証明書をロードバランサにデプロイする

### 証明書マップを使用して証明書をデプロイする

CertificateMap を作成する

```
gcloud certificate-manager maps create toge510test-site-certmap
```
```
Waiting for 'operation-1708177863925-6119426cae0e6-a146842a-1353952e' to complete...done.                                                                                                                                                       
Created certificate map [toge510test-site-certmap].
```

証明書マップエントリを作成する

```
gcloud certificate-manager maps entries create toge510test-site-cert-map-entry \
   --map="toge510test-site-certmap" \
   --certificates="wildcard-toge510test-site" \
   --hostname="dev.toge510test.site"
```
```
Waiting for 'operation-1708178186016-6119439fd9665-ebd0bef9-f7c19718' to complete...done.                                                                                                                                                       
Created certificate map entry [toge510test-site-cert-map-entry]
```

証明書マップエントリが有効であることを確認する

```
gcloud certificate-manager maps entries describe toge510test-site-cert-map-entry \
    --map="toge510test-site-certmap"
```
```
certificates:
- projects/329057445976/locations/global/certificates/wildcard-toge510test-site
createTime: '2024-02-17T13:56:26.127609647Z'
hostname: dev.toge510test.site
name: projects/dev-414608/locations/global/certificateMaps/toge510test-site-certmap/certificateMapEntries/toge510test-site-cert-map-entry
state: ACTIVE
updateTime: '2024-02-17T13:56:26.813758267Z'
```

証明書マップをターゲット プロキシに添付する

証明書の状態を表示する

```
gcloud certificate-manager certificates describe wildcard-toge510test-site
```
