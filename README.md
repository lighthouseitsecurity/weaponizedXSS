# Weaponized XSS Payloads

* a collection of XSS payloads used for:
  * demonstrating impact (Bug Bounty)
  * phishing attacks (Red Teaming)
  * raising security awareness via trainings/demos

* all of the documented payloads were explicitly confirmed to be working
  * tested in specified lab environment (as documented, per respective payload)
  * respective code can be further minimized (e.g. shorten variable names, rewrite or remove some parts of code)
  * it may be necessary to further adjust or change a payload (i.e. adapt to the target environment; e.g. payload limitations (size, content))
    * process not documented here (out of scope)

* **NOTE**: this project is work in progress - new content will be progressively added (when possible, time wise; low priority)

## Recommendations

<p align="justify">This section is included to provide an overview of recommended countermeasures for addressing security risks, related to documented XSS payloads.<p>

* [**all**] perform periodic technical IT security assessments of target organization's external and internal web applications
  * depending on the current security maturity level and available resources of the target organization, the following assessments should be considered:
    * penetration test
    * source code review
    * red teaming
    * bug bounty
* [**all**] provide end-user IT security education and security awareness trainings to target organization's employees
* [**iframe login**] for all affected login pages:
    * set directive of the `X-Frame-Options` HTTP response header to `DENY` [1]
    * set the `frame-ancestors` directive of the `Content-Security-Policy` HTTP response header's policy to `none` [2], or adjust accordingly

## References

[1] [https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)

[2] [https://portswigger.net/web-security/cross-site-scripting/content-security-policy#protecting-against-clickjacking-using-csp](https://portswigger.net/web-security/cross-site-scripting/content-security-policy#protecting-against-clickjacking-using-csp)
