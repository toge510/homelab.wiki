toge510test.site

```
gcloud certificate-manager dns-authorizations create my-dns-auth \
   --domain="toge510test.site"
```

```
wr9wu8h8@cloudshell:~ (dev-414608)$ gcloud certificate-manager dns-authorizations create my-dns-auth --domain="*.toge510test.site"
ERROR: (gcloud.certificate-manager.dns-authorizations.create) INVALID_ARGUMENT: Validation failed
- '@type': type.googleapis.com/google.rpc.BadRequest
  fieldViolations:
  - description: to issue a certificate for "*.toge510test.site", create a DnsAuthorization
      for "toge510test.site"
    field: domain
```

```
gcloud certificate-manager dns-authorizations describe my-dns-auth
```