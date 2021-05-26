> Open redirection vulnerabilities arise when an application incorporates user-controllable data into the target of a redirection in an unsafe way
___

## Index

- [Explanation](#explanation)
- [Risk Matrix](#risk-matrix)
- [Exploitations](#exploitations)
- [Fixes](#fixes)
- [Resources Over Web](#resources)
- [To do list](#to-do)

___

## Explanation<a name="explanation"></a>

1. This behavior can be leveraged to facilitate phishing attacks against users of the application.
2. The ability to use an authentic application URL, targeting the correct domain and with a valid SSL certificate (if SSL is used), lends credibility to the phishing attack because many users, even if they verify these features, will not notice the subsequent redirection to a different domain.

---

## Risk Matrix<a name="risk-matrix"></a>

1. <!-- link/list the best practices related to this -->

---

## Exploitations<a name="exploitations"></a>

1. This behavior can be leveraged to facilitate phishing attacks against users of the application.
2. The ability to use an authentic application URL, targeting the correct domain and with a valid SSL certificate (if SSL is used), lends credibility to the phishing attack because many users, even if they verify these features, will not notice the subsequent redirection to a different domain.

---

## Fixes<a name="fixes"></a>

1. If possible, applications should avoid incorporating user-controllable data into redirection targets. 
2. Do not try to write a parser for URL to check if every URL is proper
  - Not feasible, to blacklist all the possible URLs
  - There are different ways of writing the URLs, there are also URL shortener services.
3. Maintain a server-side list of all URLs that are permitted for redirection. Instead of passing the target URL as a parameter to the redirector, pass an index into this list.

> Thumb Rule: URLs are evil, URL - Unfortunate Redirect Launchers

---
## Resources Over Web<a name="resources"></a>

1. [OWASP - Unvalidated Redirects](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
2. [PortSwigger - Open Redirection](https://portswigger.net/kb/issues/00500100_open-redirection-reflected)

---

## To do list<a name="to-do"></a>

1. <!-- list of the to do points about this document, till the document is not completed -->