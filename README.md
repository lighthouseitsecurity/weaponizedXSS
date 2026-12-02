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

## XSS Phishing

<p align="justify">Social engineering attacks focus on the human factor in the security chain, which is most often its weakest link.<br>
While they fall under this (very) broad category, phishing attacks can be looked at as their most common digital form.<p>

<p align="justify">Compared to standard phishing attacks, where sensitive information is typically requested either directly or via an attacker-controlled website (i.e. both raising suspicion), XSS phishing attacks request sensitive information via the legitimate affected website (i.e. raising significantly less suspicion).<p>

<p align="justify">The idea behind XSS phishing is to leverage the visitor's/customer's trust in the affected web application, to more easily obtain the requested sensitive information from them.<br>
Since such a request for sensitive information originates from a legitimate source (i.e. the web application itself), if blended sufficiently enough into the target website (both visually and functionality wise), most users have a proven tendency of providing the requested data, without any hesitation or doubt.<p>

<p align="justify">Due to being "integrated" into the target application, XSS phishing attacks have a significantly higher success rate, compared to standard phishing attacks.<p>

<p align="justify">It should be noted that it is possible to further increase the impact of XSS phishing, by automating the attack's payload delivery process. This can be achieved by storing the payload on the server side (e.g. via Stored XSS or chaining Reflected XSS with Web Cache Poisoning), instead of having to open an URI, containing the payload, on the client side.<br>
In that case, simply navigating to a specific endpoint will trigger payload execution (exact details depend on the particular vulnerability). Moreover, the likelyhood of automated exploitation (and the overall impact) significantly increases if the affected endpoint (which provides the payload storing functionality) is a resource that is often navigated to by legitimate visitors/customers (e.g. webroot).<p>

### iframe Login

<p align="justify">This particularly devastating variant of XSS phishing loads the affected web application's login screen and hijacks its authentication logic. This is possible to achieve via (usually unauthenticated) XSS, if the affected web application's login page is "frameable" by the origin application (i.e. by itself).<p>

To further increase the likelyhood of successful exploitation, additional steps can be performed (where applicable) to make the attack appear completely legitimate:
* clear the cookie jar to remove any cookies from interfering with authentication
* remove cookie consent popup
* remove any HTML overlay (e.g. main layer screen darkening, typically related to cookie consent popup)
* change the address bar to match the login URI
* change the title of the current window to match the login URI
* full screen the iframe, without any borders

<p align="justify">Overall, once the payload loads the login screen via the iframe, it looks exactly like the original login page (<b>NOTE</b>: no page cloning involved - the iframe loads the actual login page).<p>

<p align="justify">Upon user authentication, the payload obtains the user-provided username and password and exfiltrates them to the attacker's web server.<p>

<p align="justify">Once the attacker has obtained the stolen credentials, it is just a matter of navigating to the login page and authenticating with them.<br>
This results with complete control over the victim user's account, aka Account Take Over (ATO).<p>

<p align="justify">This attack serves as a good example why 2FA/MFA should be mandatory (<b>NOTE</b>: also bypassable, but out of scope here).<p>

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
    * set the `frame-ancestors` directive of the `Content-Security-Policy` HTTP response header's policy to `none`, or adjust accordingly [2]

## References

[1] [https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)

[2] [https://portswigger.net/web-security/cross-site-scripting/content-security-policy#protecting-against-clickjacking-using-csp](https://portswigger.net/web-security/cross-site-scripting/content-security-policy#protecting-against-clickjacking-using-csp)
