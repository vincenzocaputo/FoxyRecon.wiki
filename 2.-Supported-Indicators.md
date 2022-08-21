Currently, FoxyRecon supports the following indicator types:

* Domain (`domain.xyz`, `sub.domain.xyz`)
* Public IP address (`8.8.8.8`)
* URL (`https://sub.domain.xyz/path/page.html`)
* File Hash (_MD5_, _SHA256_, _SHA512_)
* Email address (`email@example.xyz`)
* CVE (_Common Vulnerabilities and Exposures_)

FoxyRecon accepts also *defanged* indicators, that is written in such a way that they cannot become malicious hyperlinks:

* Domain (`domain[.]xyz`, `sub[.]domain[.]xyz`)
* Public IP address (`8[.]8[.]8[.]8`)
* URL (`hXXps://sub[.]domain[.]xyz/path/page[.]html`)
* Email address (`email@example[.]xyz`)




