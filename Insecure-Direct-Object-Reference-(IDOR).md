> Insecure direct object references (IDOR) are a type of access control vulnerability that arises when an application uses user-supplied input to access objects directly.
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

In simple words, if we take any kind of user input directly and use it in our queries to the database. This can happen because we missed the to check the authorisation of the user against the particular data.  

### Access privilege escalations

- **Horizontal privilege escalation** (i.e. https://insecure-website.com/customer_account?customer_number=132355), In this case is attacker or valid user of the system is able to get the data of the other customers, by changing the customer_number.
- **Vertical privilege escalation** Other way around, if user is able to enter to higher privileged information without proper authentication known as vertical privilege escalation.

### IDOR vulnerability with direct reference to static files

IDOR vulnerabilities often arise when sensitive resources are located in static files on the server-side filesystem. For example, a website might save chat message transcripts to disk using an incrementing filename, and allow users to retrieve these by visiting a URL like the following:

`https://insecure-website.com/static/12144.txt`

In this situation, an attacker can simply modify the filename to retrieve a transcript created by another user and potentially obtain user credentials and other sensitive data.

---

## Risk Matrix<a name="risk-matrix"></a>

1. <!-- link/list the best practices related to this -->

---

## Exploitations<a name="exploitations"></a>

- Horizontal privilege escalation
- Vertical privilege escalation
- Password Leakage
- Bypassing Access Controls
- IDOR vulnerability with direct reference of static files

---

## Fixes<a name="fixes"></a>

- Application should have server-side authorization checks for each object request.
- Do not rely on security by obscurity
- User/API interfaces should not refer to an internal object ID (e.g. name, file name, primary key)

### Code Snippets<a name="code-snippets"></a>


---
## Resources Over Web<a name="resources"></a>

- [Port Swigger - IDOR](https://portswigger.net/web-security/access-control/idor)

---

## To do list<a name="to-do"></a>
