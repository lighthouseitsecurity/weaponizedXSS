# [UNAUTHN] iframe Login

<p align="justify">This particularly devastating variant of XSS phishing loads the affected web application's login screen and hijacks its authentication logic. This is possible to achieve via (usually unauthenticated) XSS, if the affected web application's login page is "frameable" by the origin application (i.e. by itself).<p>

<p align="justify">To further increase the likelihood of successful exploitation, additional steps can be performed (where applicable) to make the attack appear as a completely legitimate request:<p>

* clear the cookie jar to remove any cookies from interfering with authentication
  * same for local/session storage
* remove cookie consent popup
* remove any HTML overlay (e.g. top layer screen darkening, typically related to cookie consent popup)
* change the address bar to match the login URI
* change the title of the current window to match the title of the login page
* full screen the iframe, with no border

<p align="justify">Overall, once the payload loads the login screen via the iframe as described, it looks exactly like the original login page (<b>NOTE</b>: no page cloning involved - the iframe loads the actual login page).<p>

<p align="justify">Upon successful user authentication, the payload obtains the user-provided username and password and exfiltrates them to the attacker's web server.<p>

<p align="justify">Once the attacker has obtained the stolen credentials, it is just a matter of navigating to the login page and authenticating with them.<br>
This results with gaining control over the victim user's account, aka Account Take Over (ATO).<p>

<p align="justify">This attack serves as a good example why 2FA/MFA should be mandatory (<b>NOTE</b>: also bypassable, but out of scope here).<p>

The following chapters provide concrete examples for widely-used CMS-es:
* [Drupal](https://github.com/lighthouseitsecurity/weaponizedXSS/tree/main/03_3rdPartySoftware/01_CMS/01_Drupal/02_iframeLogin)
* [Joomla](https://github.com/lighthouseitsecurity/weaponizedXSS/tree/main/03_3rdPartySoftware/01_CMS/02_Joomla/02_iframeLogin)
* [WordPress](https://github.com/lighthouseitsecurity/weaponizedXSS/tree/main/03_3rdPartySoftware/01_CMS/03_WordPress/02_iframeLogin)
