# XSS Phishing

<p align="justify">Social engineering attacks focus on the human factor in the security chain, which is most often its weakest link.<br>
While they fall under this (very) broad category, phishing attacks can be looked at as their most common digital form.<p>

<p align="justify">Compared to standard phishing attacks, where sensitive information is typically requested either directly or via an attacker-controlled website (i.e. both raising suspicion), XSS phishing attacks request sensitive information via the legitimate affected website (i.e. raising significantly less suspicion).<p>

<p align="justify">The idea behind XSS phishing is to leverage the visitor's/customer's trust in the affected web application, to more easily obtain the requested sensitive information from them.<br>
Since such a request for sensitive information originates from a legitimate source (i.e. the web application itself), if blended sufficiently enough into the target website (both visually and functionality wise), most users have a proven tendency of providing the requested data, without any hesitation or doubt.<p>

<p align="justify">Due to being "integrated" into the target application, XSS phishing attacks have a significantly higher success rate, compared to standard phishing attacks.<p>

<p align="justify">It should be noted that it is possible to further increase the impact of XSS phishing, by automating the attack's payload delivery process. This can be achieved by storing the payload on the server side (e.g. via Stored XSS or chaining Reflected XSS with Web Cache Poisoning), instead of having to open an URI, containing the payload, on the client side.<br>
In that case, simply navigating to a specific endpoint will trigger payload execution (exact details depend on the particular vulnerability). Moreover, the likelyhood of automated exploitation (and the overall impact) significantly increases if the affected endpoint (which provides the payload storing functionality) is a resource that is often navigated to by legitimate visitors/customers (e.g. webroot).<p>

## iframe Login

<p align="justify">This particularly devastating variant of XSS phishing loads the affected web application's login screen and hijacks its authentication logic. This is possible to achieve via (usually unauthenticated) XSS, if the affected web application's login page is "frameable" by the origin application (i.e. by itself).<p>

<p align="justify">To further increase the likelyhood of successful exploitation, additional steps can be performed (where applicable) to make the attack appear completely legitimate:<p>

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

The following chapters provide concrete examples for widely-used CMS-es:
* [Drupal](https://github.com/lighthouseitsecurity/weaponizedXSS/tree/main/CMS/Drupal/IframeLogin)
* [Joomla](https://github.com/lighthouseitsecurity/weaponizedXSS/tree/main/CMS/Joomla/IframeLogin)
* [WordPress](https://github.com/lighthouseitsecurity/weaponizedXSS/tree/main/CMS/WordPress/IframeLogin)
