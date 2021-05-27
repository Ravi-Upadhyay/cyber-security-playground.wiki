> Server-side request forgery (also known as SSRF) is a web security vulnerability that allows an attacker to induce the server-side application to make HTTP requests to an arbitrary domain of the attacker's choosing.
___

## Index

- [Explanation](#explanation)
- [Risk Matrix](#risk-matrix)
- [Exploitations](#exploitations)
- [Fixes](#fixes)
    - [Tips & Tricks](#tips-tricks)
    - [Code Snippets](#code-snippets)
- [Resources Over Web](#resources)
- [To do list](#to-do)

___

## Explanation<a name="explanation"></a>

The target application may have functionality for importing data from a URL, publishing data to a URL or otherwise reading data from a URL that can be tampered with. The attacker modifies the calls to this functionality by supplying a completely different URL or by manipulating how URLs are built (path traversal etc.)

Parameter tampering, allowing an attacker to send requests on behalf of the web application server, making it to appear internal for the victim server.

- Cloud server meta-data - For example AWS provide a REST interface on `http://169.254.169.254/` where important configuration and keys can be extracted.
- Database HTTP interfaces.
- Internal REST interfaces.
- Files - using `<file://>` URIs

### SSRF attacks against server itself



---

## Risk Matrix<a name="risk-matrix"></a>

- Server Side Request Forgery is a severe vulnerability, so depending on the possible impact it can be considered as High risk or even Critical (especially if OS command execution can be achieved).

---

## Exploitations<a name="exploitations"></a>

- A successful SSRF attack can often result in unauthorized actions or access to data within the organization, either in the vulnerable application itself or on other back-end systems that the application can communicate with. Often exploit trust relationships.
- In some situations, the SSRF vulnerability might allow an attacker to perform arbitrary command execution.

### Check all the open ports

- One can use a tool called **nmap** to see all the open ports of a server (externally). For more details see [Here](https://github.com/Ravi-Upadhyay/cyber-security-playground/wiki/Tools#st-nmap) 
- To exploit, we can check common ports (internally) i.e. for checking sql port we can construct URL `http://127.0.0.1`. For the list of the common ports, see [Here](https://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-sg-en-4/ch-ports.html)

---

## Fixes<a name="fixes"></a>

- Avoid user input to make requests on behalf of server.
- All internal resources should have proper authentication mechanisms. It is common that security of internal systems as databases, mongoDB, Redis, ElasticSearch are not properly secured. 
- Create white-list of the accepted IP address and DNS records of internal server connections. 
- Disable unused URL schemas/ports. i.e. ftp://, file://, dict://

### Tips & Tricks<a name="tips-tricks"></a>

- Blacklist based input filters is not good option as there are several ways to circumvent. For more details [Here](https://github.com/Ravi-Upadhyay/cyber-security-playground/wiki/Useful-Concepts#ip-address-representations)

### Code Snippets<a name="code-snippets"></a>


```java

```

---
## Resources Over Web<a name="resources"></a>

- [Port Swigger - SSRF](https://portswigger.net/web-security/ssrf)
- [OWASP - SSRF](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)
- [OWASP - SSRF Bible PDF](https://cheatsheetseries.owasp.org/assets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet_SSRF_Bible.pdf)
- [OWASP - Cheatsheet - SSRF](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Exploiting Open Internal Ports - List of common ports](https://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-sg-en-4/ch-ports.html)

---

## To do list<a name="to-do"></a>

[ ] Integrate the OWASP example or lab activity
