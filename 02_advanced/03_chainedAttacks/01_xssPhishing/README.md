# XSS Phishing

<p align="justify">Social engineering attacks focus on the human factor in the security chain, which is most often its weakest link.<br>
While they fall under this (very) broad category, phishing attacks can be looked at as their most common digital form.<p>

<p align="justify">Compared to standard phishing attacks, where sensitive information is typically requested either directly or via an attacker-controlled website (i.e. both raising suspicion), XSS phishing attacks request sensitive information via the legitimate affected website (i.e. raising significantly less suspicion).<p>

<p align="justify">The idea behind XSS phishing is to leverage the visitor's/customer's trust in the affected web application, to more easily obtain the requested sensitive information from them.<br>
Since such a request for sensitive information originates from a legitimate source (i.e. the web application itself), if blended sufficiently enough into the target website (both visually and functionality wise), most users have a proven tendency of providing the requested data, without any hesitation or doubt.<p>

<p align="justify">Due to being "integrated" into the target application, XSS phishing attacks have a significantly higher success rate, compared to standard phishing attacks.<p>

<p align="justify">It should be noted that it is possible to further increase the impact of XSS phishing, by automating the attack's payload delivery process. This can be achieved by storing the payload on the server side (e.g. via Stored XSS or chaining Reflected XSS with Web Cache Poisoning), instead of having to open an URI, containing the payload, on the client side.<br>
In that case, simply navigating to a specific endpoint will trigger payload execution (exact details depend on the particular vulnerability). Moreover, the likelihood of automated exploitation (and the overall impact) significantly increases if the affected endpoint (which provides the payload storing functionality) is a resource that is often navigated to by legitimate visitors/customers (e.g. webroot, search, dashboard, profile).<p>
