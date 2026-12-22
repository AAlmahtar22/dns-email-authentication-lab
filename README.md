Custom Domain DNS, GitHub Pages & Email Authentication Lab

Hands-on DNS and email authentication lab using businesstechfiles.online (registered at Porkbun, authoritative DNS on Cloudflare, test GitHub Pages site on pages.businesstechfiles.online, and custom-domain email on Zoho Mail).

Record Types Used


Record Type	Purpose
NS
	Identifies the authoritative nameservers answering DNS queries for the domain.
A
	Maps a hostname or apex domain directly to an IPv4 address.
CNAME
	Points a subdomain alias to another hostname.
MX
	Directs incoming email to mail servers ordered by priority (lowest number first).
TXT
	Stores text records for domain verification, SPF, DKIM, and DMARC.

Record Types UsedExport to Sheets

DNS Records Created (Sanitized)


Type	Name	Target / Value	Priority	TTL
CNAME
	pages	aalmahtar22.github.io	—	300s
MX
	@	mx.zoho.com	10	600s
MX
	@	mx2.zoho.com	20	600s
MX
	@	mx3.zoho.com	50	600s
TXT
	@	v=spf1 include:zohomail.com ~all	—	600s
TXT
	@	zoho-verification=<REDACTED>.zmverify.zoho.com	—	600s
TXT
	zmail._domainkey	v=DKIM1; k=rsa; p=<REDACTED>	—	Auto
TXT
	_dmarc	v=DMARC1; p=none;	—	Auto

DNS Records Created (Sanitized)Export to Sheets

Verified CLI Output (Sanitized)

text
$ dig businesstechfiles.online TXT
businesstechfiles.online. 600 IN TXT "v=spf1 include:zohomail.com ~all"
businesstechfiles.online. 600 IN TXT "zoho-verification=<REDACTED>.zmverify.zoho.com"

$ nslookup -type=MX businesstechfiles.online
businesstechfiles.online  mail exchanger = 10 mx.zoho.com.
businesstechfiles.online  mail exchanger = 20 mx2.zoho.com.
businesstechfiles.online  mail exchanger = 50 mx3.zoho.com.

$ dig zmail._domainkey.businesstechfiles.online TXT +short
"v=DKIM1; k=rsa; p=<REDACTED>"

$ dig _dmarc.businesstechfiles.online TXT +short
"v=DMARC1; p=none;"

$ dig pages.businesstechfiles.online CNAME
pages.businesstechfiles.online. 300 IN CNAME aalmahtar22.github.io.
Use code with caution.

Troubleshooting Log (Controlled Fault Test)

• Symptom: At 14:53:42 EST, querying dig pages.businesstechfiles.online CNAME against 1.1.1.1 returned status: NOERROR pointing to aalmahtar22.github.ioo. (TTL: 300s). The root domain (businesstechfiles.online) remained unaffected because it is served separately by Cloudflare Pages.
• Cause: Intentional typo in the pages subdomain CNAME target (aalmahtar22.github.ioo instead of aalmahtar22.github.io), isolating the failure strictly to the pages subdomain while DNS itself still returned NOERROR for the existing record.
• Fix: Restored the pages CNAME target to aalmahtar22.github.io in Cloudflare DNS. Verified recovery against 1.1.1.1 at 15:12:22 EST (status: NOERROR, pages.businesstechfiles.online. 300 IN CNAME aalmahtar22.github.io., query time 52 msec).
