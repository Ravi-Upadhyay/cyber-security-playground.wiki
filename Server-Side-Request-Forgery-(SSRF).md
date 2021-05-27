> Server-side request forgery (also known as SSRF) is a web security vulnerability that allows an attacker to induce the server-side application to make HTTP requests to an arbitrary domain of the attacker's choosing.
___

## Index

- [Explanation](#explanation)
- [Risk Matrix](#risk-matrix)
- [Exploitations](#exploitations)
- [Fixes](#fixes)
    - [Code Snippets](#code-snippets)
- [Resources Over Web](#resources)
- [To do list](#to-do)

___

## Explanation<a name="explanation"></a>

Parameter tampering, allowing an attacker to send requests on behalf of the web application server, making it to appear internal for the victim server.

---

## Risk Matrix<a name="risk-matrix"></a>

- Server Side Request Forgery is a severe vulnerability, so depending on the possible impact it can be considered as High risk or even Critical (especially if OS command execution can be achieved).

---

## Exploitations<a name="exploitations"></a>

- A successful SSRF attack can often result in unauthorized actions or access to data within the organization, either in the vulnerable application itself or on other back-end systems that the application can communicate with. Often exploit trust relationships.
- In some situations, the SSRF vulnerability might allow an attacker to perform arbitrary command execution.

---

## Fixes<a name="fixes"></a>



### Code Snippets<a name="code-snippets"></a>


```java

```

---
## Resources Over Web<a name="resources"></a>

- [Port Swigger - SSRF](https://portswigger.net/web-security/ssrf)
- [OWASP - IDOR Cheatsheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

---

## To do list<a name="to-do"></a>

[ ] Integrate the OWASP example or lab activity
