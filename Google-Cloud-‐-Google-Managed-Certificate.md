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
  data: b1384bed-2069-4c19-b924-488a7bb35c58.9.authorize.certificatemanager.goog.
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
gcloud dns record-sets transaction add b1384bed-2069-4c19-b924-488a7bb35c58.9.authorize.certificatemanager.goog. \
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
  MIIFejCCBGKgAwIBAgIQWxHXNHQLPSQKM62Bv9dELTANBgkqhkiG9w0BAQsFADBG
  MQswCQYDVQQGEwJVUzEiMCAGA1UEChMZR29vZ2xlIFRydXN0IFNlcnZpY2VzIExM
  QzETMBEGA1UEAxMKR1RTIENBIDFENDAeFw0yNDAyMTcxMDQzMzFaFw0yNDA1MTcx
  MTM5MjdaMB0xGzAZBgNVBAMMEioudG9nZTUxMHRlc3Quc2l0ZTCCASIwDQYJKoZI
  hvcNAQEBBQADggEPADCCAQoCggEBAKDIupm/tO4ih97x6TwMkO6ZvMxFzGBTCIeU
  ZpRjS2QlrmjaZ+kNx9hIaNknF48Veboasyb0skFnHxFQUwcdZRFj3Ye1x9MKljtw
  rC1r/UxGKBSxFzOkPMNxTjsF9Dby3/xjecnyEsKgJLqQFp1QqaNj/VPOO+Cklg7y
  Hmr5LdEHV7F86OX2Y7ZWgMCxVyrwRHGAgjNk/gjLGYOyzlAHD1bnz9H6f6UC03ZL
  31G7CkbwfVuWPM3s0DSzMeIh34MlPDKzC8Wdbdmvwiq3NYgI17gNBslGHRFURNIj
  /IEmXWydLl2QwfY+7q1ifgSqcbf/OrygCBKuqtikq0Zr7mV42hMCAwEAAaOCAosw
  ggKHMA4GA1UdDwEB/wQEAwIFoDATBgNVHSUEDDAKBggrBgEFBQcDATAMBgNVHRMB
  Af8EAjAAMB0GA1UdDgQWBBS4DPBtGv292iIFlW14jVArA2Cy2TAfBgNVHSMEGDAW
  gBQl4hgOsleRlCrl1F2GkIPeU7O4kjB4BggrBgEFBQcBAQRsMGowNQYIKwYBBQUH
  MAGGKWh0dHA6Ly9vY3NwLnBraS5nb29nL3MvZ3RzMWQ0L004ZzNDbzM4RHlzMDEG
  CCsGAQUFBzAChiVodHRwOi8vcGtpLmdvb2cvcmVwby9jZXJ0cy9ndHMxZDQuZGVy
  MC8GA1UdEQQoMCaCEioudG9nZTUxMHRlc3Quc2l0ZYIQdG9nZTUxMHRlc3Quc2l0
  ZTAhBgNVHSAEGjAYMAgGBmeBDAECATAMBgorBgEEAdZ5AgUDMDwGA1UdHwQ1MDMw
  MaAvoC2GK2h0dHA6Ly9jcmxzLnBraS5nb29nL2d0czFkNC9tTGJvUDhzX0J0QS5j
  cmwwggEEBgorBgEEAdZ5AgQCBIH1BIHyAPAAdgDuzdBk1dsazsVct520zROiModG
  fLzs3sNRSFlGcR+1mwAAAY224PPaAAAEAwBHMEUCIDwFayLId0MqE9Z9A53f/Mil
  XBRafPExNSONq7CTLPQPAiEA86kd16XjNnZuP4pky3RGOw/jR1zBWshZ6g04/8Ng
  Vy0AdgBIsONr2qZHNA/lagL6nTDrHFIBy1bdLIHZu7+rOdiEcwAAAY224PP+AAAE
  AwBHMEUCIA52c+pf6bGIHR3u0abC6mXPN+j89RKqkysEdnxQqOHYAiEA9wxl6JfP
  4OcBry3Nd3lszBuYeJqm+VUuQeUOnVGSZsIwDQYJKoZIhvcNAQELBQADggEBAJlj
  iC9SgNgVS/qpezrel/vTXlk9krwvs50dwC2RiYdzSwtE6VRRzLoIdJgjC422mHAA
  P4sKKLUnAjbZOrVUTVzORImIR5Dy9OEKUNWKxTJRiKHd+ecmHyCzGSmlUxw+Zt4f
  QzplIauS3u2EVgZ1E1LoGCuEhtNSRpnc3JaC+txMi7hYMWOtJUDm5gMnzUwidBo1
  r/nGODVuAzBEnUMbr2IwKIF6orpqf7rL6ygu5Fq+7IDFAyecCTKFyi75XQlUOWub
  dr+syAP2XRt/OGt7lsY/zi41usDcQPjxaKAGlvQOUGoF9HQvev64fZyOPsD9iEVu
  h50VTurkZs4SOf3Gybg=
  -----END CERTIFICATE-----
  -----BEGIN CERTIFICATE-----
  MIIFjDCCA3SgAwIBAgINAgCOsgIzNmWLZM3bmzANBgkqhkiG9w0BAQsFADBHMQsw
  CQYDVQQGEwJVUzEiMCAGA1UEChMZR29vZ2xlIFRydXN0IFNlcnZpY2VzIExMQzEU
  MBIGA1UEAxMLR1RTIFJvb3QgUjEwHhcNMjAwODEzMDAwMDQyWhcNMjcwOTMwMDAw
  MDQyWjBGMQswCQYDVQQGEwJVUzEiMCAGA1UEChMZR29vZ2xlIFRydXN0IFNlcnZp
  Y2VzIExMQzETMBEGA1UEAxMKR1RTIENBIDFENDCCASIwDQYJKoZIhvcNAQEBBQAD
  ggEPADCCAQoCggEBAKvAqqPCE27l0w9zC8dTPIE89bA+xTmDaG7y7VfQ4c+mOWhl
  UebUQpK0yv2r678RJExK0HWDjeq+nLIHN1Em5j6rARZixmyRSjhIR0KOQPGBMUld
  saztIIJ7O0g/82qj/vGDl//3t4tTqxiRhLQnTLXJdeB+2DhkdU6IIgx6wN7E5NcU
  H3Rcsejcqj8p5Sj19vBm6i1FhqLGymhMFroWVUGO3xtIH91dsgy4eFKcfKVLWK3o
  2190Q0Lm/SiKmLbRJ5Au4y1euFJm2JM9eB84Fkqa3ivrXWUeVtye0CQdKvsY2Fka
  zvxtxvusLJzLWYHk55zcRAacDA2SeEtBbQfD1qsCAwEAAaOCAXYwggFyMA4GA1Ud
  DwEB/wQEAwIBhjAdBgNVHSUEFjAUBggrBgEFBQcDAQYIKwYBBQUHAwIwEgYDVR0T
  AQH/BAgwBgEB/wIBADAdBgNVHQ4EFgQUJeIYDrJXkZQq5dRdhpCD3lOzuJIwHwYD
  VR0jBBgwFoAU5K8rJnEaK0gnhS9SZizv8IkTcT4waAYIKwYBBQUHAQEEXDBaMCYG
  CCsGAQUFBzABhhpodHRwOi8vb2NzcC5wa2kuZ29vZy9ndHNyMTAwBggrBgEFBQcw
  AoYkaHR0cDovL3BraS5nb29nL3JlcG8vY2VydHMvZ3RzcjEuZGVyMDQGA1UdHwQt
  MCswKaAnoCWGI2h0dHA6Ly9jcmwucGtpLmdvb2cvZ3RzcjEvZ3RzcjEuY3JsME0G
  A1UdIARGMEQwCAYGZ4EMAQIBMDgGCisGAQQB1nkCBQMwKjAoBggrBgEFBQcCARYc
  aHR0cHM6Ly9wa2kuZ29vZy9yZXBvc2l0b3J5LzANBgkqhkiG9w0BAQsFAAOCAgEA
  IVToy24jwXUr0rAPc924vuSVbKQuYw3nLflLfLh5AYWEeVl/Du18QAWUMdcJ6o/q
  FZbhXkBH0PNcw97thaf2BeoDYY9Ck/b+UGluhx06zd4EBf7H9P84nnrwpR+4GBDZ
  K+Xh3I0tqJy2rgOqNDflr5IMQ8ZTWA3yltakzSBKZ6XpF0PpqyCRvp/NCGv2KX2T
  uPCJvscp1/m2pVTtyBjYPRQ+QuCQGAJKjtN7R5DFrfTqMWvYgVlpCJBkwlu7+7KY
  3cTIfzE7cmALskMKNLuDz+RzCcsYTsVaU7Vp3xL60OYhqFkuAOOxDZ6pHOj9+OJm
  YgPmOT4X3+7L51fXJyRH9KfLRP6nT31D5nmsGAOgZ26/8T9hsBW1uo9ju5fZLZXV
  VS5H0HyIBMEKyGMIPhFWrlt/hFS28N1zaKI0ZBGD3gYgDLbiDT9fGXstpk+Fmc4o
  lVlWPzXe81vdoEnFbr5M272HdgJWo+WhT9BYM0Ji+wdVmnRffXgloEoluTNcWzc4
  1dFpgJu8fF3LG0gl2ibSYiCi9a6hvU0TppjJyIWXhkJTcMJlPrWx1VytEUGrX2l0
  JDwRjW/656r0KVB02xHRKvm2ZKI03TglLIpmVCK3kBKkKNpBNkFt8rhafcCKOb9J
  x/9tpNFlQTl7B39rJlJWkR17QnZqVptFePFORoZmFzM=
  -----END CERTIFICATE-----
  -----BEGIN CERTIFICATE-----
  MIIFYjCCBEqgAwIBAgIQd70NbNs2+RrqIQ/E8FjTDTANBgkqhkiG9w0BAQsFADBX
  MQswCQYDVQQGEwJCRTEZMBcGA1UEChMQR2xvYmFsU2lnbiBudi1zYTEQMA4GA1UE
  CxMHUm9vdCBDQTEbMBkGA1UEAxMSR2xvYmFsU2lnbiBSb290IENBMB4XDTIwMDYx
  OTAwMDA0MloXDTI4MDEyODAwMDA0MlowRzELMAkGA1UEBhMCVVMxIjAgBgNVBAoT
  GUdvb2dsZSBUcnVzdCBTZXJ2aWNlcyBMTEMxFDASBgNVBAMTC0dUUyBSb290IFIx
  MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAthECix7joXebO9y/lD63
  ladAPKH9gvl9MgaCcfb2jH/76Nu8ai6Xl6OMS/kr9rH5zoQdsfnFl97vufKj6bwS
  iV6nqlKr+CMny6SxnGPb15l+8Ape62im9MZaRw1NEDPjTrETo8gYbEvs/AmQ351k
  KSUjB6G00j0uYODP0gmHu81I8E3CwnqIiru6z1kZ1q+PsAewnjHxgsHA3y6mbWwZ
  DrXYfiYaRQM9sHmklCitD38m5agI/pboPGiUU+6DOogrFZYJsuB6jC511pzrp1Zk
  j5ZPaK49l8KEj8C8QMALXL32h7M1bKwYUH+E4EzNktMg6TO8UpmvMrUpsyUqtEj5
  cuHKZPfmghCN6J3Cioj6OGaK/GP5Afl4/Xtcd/p2h/rs37EOeZVXtL0m79YB0esW
  CruOC7XFxYpVq9Os6pFLKcwZpDIlTirxZUTQAs6qzkm06p98g7BAe+dDq6dso499
  iYH6TKX/1Y7DzkvgtdizjkXPdsDtQCv9Uw+wp9U7DbGKogPeMa3Md+pvez7W35Ei
  Eua++tgy/BBjFFFy3l3WFpO9KWgz7zpm7AeKJt8T11dleCfeXkkUAKIAf5qoIbap
  sZWwpbkNFhHax2xIPEDgfg1azVY80ZcFuctL7TlLnMQ/0lUTbiSw1nH69MG6zO0b
  9f6BQdgAmD06yK56mDcYBZUCAwEAAaOCATgwggE0MA4GA1UdDwEB/wQEAwIBhjAP
  BgNVHRMBAf8EBTADAQH/MB0GA1UdDgQWBBTkrysmcRorSCeFL1JmLO/wiRNxPjAf
  BgNVHSMEGDAWgBRge2YaRQ2XyolQL30EzTSo//z9SzBgBggrBgEFBQcBAQRUMFIw
  JQYIKwYBBQUHMAGGGWh0dHA6Ly9vY3NwLnBraS5nb29nL2dzcjEwKQYIKwYBBQUH
  MAKGHWh0dHA6Ly9wa2kuZ29vZy9nc3IxL2dzcjEuY3J0MDIGA1UdHwQrMCkwJ6Al
  oCOGIWh0dHA6Ly9jcmwucGtpLmdvb2cvZ3NyMS9nc3IxLmNybDA7BgNVHSAENDAy
  MAgGBmeBDAECATAIBgZngQwBAgIwDQYLKwYBBAHWeQIFAwIwDQYLKwYBBAHWeQIF
  AwMwDQYJKoZIhvcNAQELBQADggEBADSkHrEoo9C0dhemMXoh6dFSPsjbdBZBiLg9
  NR3t5P+T4Vxfq7vqfM/b5A3Ri1fyJm9bvhdGaJQ3b2t6yMAYN/olUazsaL+yyEn9
  WprKASOshIArAoyZl+tJaox118fessmXn1hIVw41oeQa1v1vg4Fv74zPl6/AhSrw
  9U5pCZEt4Wi4wStz6dTZ/CLANx8LZh1J7QJVj2fhMtfTJr9w4z30Z209fOU0iOMy
  +qduBmpvvYuR7hZL6Dupszfnw0Skfths18dG9ZKb59UhvmaSGZRVbNQpsg3BZlvi
  d0lIKO2d1xozclOzgjXPYovJJIultzkMu34qQb9Sz/yilrbCgj8=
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
