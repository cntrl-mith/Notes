---
aliases:
  - SSRF
draft: false
tags:
  - vulnerabilities
  - Pothole
---
## SSRF Definition
- web security vulnerability[^1]
- Attacker causes the **server-side application** to make requests to an unintended location.
- Typically involves the server connecting to an *internal-only* service within the organisation. 
- Other cases include forcing the server to connect to arbitrary *external* system.
## SSRF Impact
- unauthorised actions
- access to internal data
- arbitrary command execution
- In the case of connections to external systems, might result in **malicious onwards attacks** that appear to come from the organisation hosting the vulnerable application.
## Common SSRF Attack
### SSRF Attacks Against the Server
-  Cause the application to make an HTTP request back to the server that is hosting the application, via its **loopback network interface** (see [[Basic Router Configuration#IPv4 Loopback Interfaces|Loopback Interface]]).
- Supply a URL with a **hostname** like:
	- `127.0.0.1`
	  (reserved IP address that points to the loopback adapter)
	- `localhost`
	  (commonly used name for the same adapter)
#### Server Attack Scenario
Imagine a shopping app that lets us see if an item is in stock. To provide the stock information, the application queries various back-end REST APIs.

It does this by passing the URL to the relevant back-end API endpoint ==via a front-end HTTP request==. When we view the stock status for an item, the browser makes the following request:
```
POST /product/stock HTTP/1.0 Content-Type: application/x-www-form-urlencoded Content-Length: 118 stockApi=http://stock.weliketoshop.net:8080/product/stock/check%3FproductId%3D6%26storeId%3D1
```

This causes the server to make a request to the specified URL, retrieve the stock status, and return that back to us.

As an attacker, what we can do is **modify the request** to specify a URL local to the server, like `http://localhost/admin`:
``` 
POST /product/stock HTTP/1.0 Content-Type: application/x-www-form-urlencoded Content-Length: 118 stockApi=http://localhost/admin
```

The server then fetches the contents of the `/admin` URL and returns it to us.

>[!Question] Why not access the `/admin` URL directly ourselves?
>Sure, we could try to access the `/admin` URL themselves, but if they aren't total idiots they'll **restrict access** to only authenticated users or the server. 
>
>Thus, by utilising the *local machine* which it considers trusted, we bypass authorisation completely and obtain admin.

>[!Question] Why is the local machine implicitly trusted?
>There are various reasons:
>- Access control check happens in a different component that sits **in front** of the application server, but the SSRF connection is made back to the server, bypassing it.
>- For disaster recovery purposes (i.e. alamak saya lupa passsword), the application allows admin access **without logging in** as long as the request comes from the local machine. This assumes that only a fully trusted user comes from the local machine.
>- The admin interface listens on a **different port number** to the main app, unreachable directly by users, and so assumed safe.
### SSRF Attack Against Other Back-End Systems
In some cases, the application server is able to interact with back-end systems that aren't directly reachable by users. These systems often have non-routable **private IP addresses**. 

Since the back-end systems are protected by the network topology, they often have a weaker security posture. In many cases, internal back-end systems have sensitive functionality that can be accessed without authentication by anyone able to interact with the systems.

In the previous [[#Server Attack Scenario|scenario]], imagine there is an administrative interface at the back-end URL `http://192.168.0.68/admin`. 

An attacker can submit the following request to exploit the SSRF vulnerability, and access the administrative interface:
```
POST /product/stock HTTP/1.0 Content-Type: application/x-www-form-urlencoded Content-Length: 118 stockApi=http://192.168.0.68/admin
```
## Circumventing Common SSRF Defenses
### SSRF with Blacklist-Based Input Filters
Some apps ==block certain inputs==, like ones that contain hostnames like `127.0.0.1` or `localhost`, or sensitive URLs like `admin`. 

These can be circumvented with: 

- Using an **alternative IP representation** of `127.0.0.1`, including:
	- `2130706433`
	- `017700000001`
	- `127.1`
- Register **our own domain name** that resolves to `127.0.0.1`.
- Obfuscate blocked strings using **URL encoding** or **case variation**.
- Provide a **URL that you control**, which redirects to the target URL. Try using different *redirect codes* or *different protocols* for the target URL.
  For instance, change `http:` to `https:` URL during the redirect can bypass some anti-SSRF filters.
### SSRF with Whitelist-Based Input Filters
Some apps only ==allow certain inputs== that match their criteria. Maybe it looks for a match at the beginning of the input, or contained in it.

While more secure than a blacklist, we might be able to bypass this by exploiting inconsistencies in the *URL parsing*, since the URL specifications contains features easy to overlook:
- You can **embed credentials** in a URL before the hostname, using the `@` hostname. 
  `https://expected-host:fakepassword@evil-host`
- Use the `#` character to indicate a URL fragment. 
  `https://evil-host#expected-host`
- leverage the **DNS naming hierarchy** to place required input into a fully-qualified DNS name that you control.
  `https://expected-host.evil-host`
- You can **URL-encode characters** to confuse the URL-parsing code. This is particularly useful if the code that implements the filter handles URL-encoded characters *differently* than the code that performs the back-end HTTP request.
- You can also try **double-encoding** characters; some servers *recursively* URL-decode the input they receive, which can lead to further discrepancies.
- You can combine these differente techniques together.
### Bypassing SSRF Filters via Open Redirection
In the previous [[#Server Attack Scenario|scenario]], imagine the user-submitted URL is strictly validated to prevent malicious exploitation of the SSRF behavior. However, the application whose URLs are allowed contains an **open redirection vulnerability**.

Provided the API used to make the back-end HTTP request supports redirections, we can construct a URL that satisfies the filter:
``` 
/product/nextProduct?currentProductId=6&path=http://evil-user.net
```
Which then returns a redirection to the back end target:
``` 
http://evil-user.net
```
What we can do is **leverage this 2nd redirection** to bypass the URL filter, and exploit the SSRF vulnerability as follows:
``` 
POST /product/stock HTTP/1.0 
Content-Type: application/x-www-form-urlencoded Content-Length: 118 stockApi=http://weliketoshop.net/product/nextProduct?currentProductId=6&path=http://192.168.0.68/admin`
```
This SSRF exploit works because the application already validated that the *initial url* is on an allowed domain, which it is because we haven't tampered with it. The application then requests the *supplied URL*, which we tamper with so that it follows the redirection to the internal URL that we choose.
## Blind SSRF Vulnerabilities
- When a user can cause an application to issue a back-end HTTP request to a supplied URL, but the response from the back-end request is ==not returned== to the application's front-end response.
- Harder to exploit.
- Sometimes leads to **full remote code execution** on the server or other back-end components.
### Finding Blid SSRF Vulnerabilities
The most *reliable* way is **out-of-band (OAST) techniques**. This involves attempting to trigger a HTTP request to an external system that **we control**, then monitoring the network interactions from it. Burp Collaborator can help with this.

>[!Note] DNS Lookup without HTTP Request
>It is common when testing for SSRF vulnerabilities to observe a DNS look-up for the supplied Collaborator domain, but no subsequent HTTP request. 
>
>This typically happens because the application attempted to make an HTTP request to the domain, which caused the initial DNS lookup, but the actual HTTP request was **blocked by network-level filtering**. It is relatively common for infrastructure to allow outbound DNS traffic, since this is needed for so many purposes, but block HTTP connections to unexpected destinations.

Of course, identifying a vulnerability that triggers out-of-band HTTP requests doesn't mean we can immediately exploit it. After all, we still can't see the response. 

What we can do is leverage it to **probe for other vulnerabilities** in the server or other back-end systems, like:
- blindly sweep the internal IP address space
- send payloads designed to detect well-known vulnerabilities

These may uncover a critical vulnerability or an unpatched internal server.

Another avenue we can explore is inducing the application to connect to a system under our control, and **return malicious responses** to the HTTP client that makes the connection. If we can exploit a serious client-side vulnerability in the server's HTTP implementation, remote code execution might be achievable within the application infrastructure.
## Finding Hidden Attack Surfaces for SSRF Vulnerabilities
### Partial URLs in Request
- **attack surface: URL Header**
- Application places only a **hostname** or **part of a URL path** into the request parameters, which are incorporated server-side into a full requested URL.
- Full SSRF exploitability might be *limited* since we can only control part of the URL.
### URLS Within Data Formats
- **attack surface: Data Format**
- Application transmits datas in formats with a specification that **allows us to include URLs** that might get requested by the data parser.
- A good example is the *XML data format*, which has been widely used and vulnerable to [[XXE Injection]].
### SSRF via the Referer Header
- **attack surface: Referrer Header**
- Application uses server-side analytics software to track visitors, thus **logging the Referrer header** in requests to track incoming links.
- The analytics software then visits any third-party URLs that show up in the Referrer header to analyse its contents, including the anchor text used in the incoming links.

# Potholes
https://www.youtube.com/watch?v=D1S-G8rJrEk
https://portswigger.net/blog/cracking-the-lens-targeting-https-hidden-attack-surface#aux
https://portswigger.net/web-security/ssrf/url-validation-bypass-cheat-sheet

[^1]: https://portswigger.net/web-security/ssrf
