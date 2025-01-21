Using the following sources:

* https://www.techepages.com/list-of-all-dns-records-with-examples/

There are a number of important record types, which are as follows:

**A** - These convert domain names into IPv4 addresses.
**AAAA** - These convert domain names into IPv6 addresses.
**CNAME** - These convert domain names into other domain names.

Their form is as follows:

```
domain.name. <TTL> IN (A/AAAA/CNAME) <IP address/domain>
```

The above three are the most important types of DNS records. Without them, the internet as we know it would cease to exist. When you type a website into your search bar, these records are what tells the DNS where to send you.

**MX** - These assign mail servers to domain names as follows:

```
domain.name. <TTL> IN MX <priority number> <domain>
```

The lower the priority number, the higher the mail server's priority. This allows a domain to have multiple mail servers assigned to it.

**SOA** - These are complicated records that tell clients the DNS's own:

* Authoritative name server
* Admin email
* Refresh and retry times
* Expiration time
* Minimum time to live

All DNS zones have an SOA record.

**NS** - These are name server records, and are structured similarly to CNAME records.

There's no priority number for name server records, but these direct clients to authoritative name servers for a given domain.

**PTR** - These are pointer records, and are structured as follows:

```
<reversed-ip-address>.ip-addr.arpa. <TTL> IN PTR domain.name
```

These are the inverse of A records - These convert IP addresses to domain names. This is why reverse lookup works.

**CAA** - These are certificate authority records, and tell clients who's allowed to issue a certificate for a given domain.
**CERT** - These are certificate records, and tell clients what the certificate for a domain should be.

These play crucial roles in protecting people's digital security and making encrypted web traffic possible.
