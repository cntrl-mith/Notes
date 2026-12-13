---
aliases:
- 
draft: true
tags:
- CTF
---
- PHP 2 Shell vulnerability
- Australia nation-wide cyberattack
- OWASP Top 10 
### Web Vuln Sources
- outdated libraries
- protocol risks that occcur regardless of language and framework
  *ex: unencrypted FTP, obsolete SSL*
### SQL Injection
- when untrusted input changes a database query, breaching it
- easy to fix, but also easy to launch
- `' OR '1'= '1`
### cOMMAND iNJECTION
- injecting system commands to a computer using a website
- application fails to check input that goes into the system shell
- common when a dev adds `system() os library` without proper sanitisation
### Directory Traversal
Don't do question 4, since *apparently* APU wifi blocks you.