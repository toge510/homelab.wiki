toge510test.site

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