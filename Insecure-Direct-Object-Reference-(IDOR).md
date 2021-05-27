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
- If you have to send any identifier to the FE, it should be hashed using a SALT

### Code Snippets<a name="code-snippets"></a>

For the complete example you can visit [Here](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
```java
import javax.xml.bind.DatatypeConverter;
import java.io.UnsupportedEncodingException;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;

/**
 * Handle the creation of ID that will be send to front end side
 * in order to prevent IDOR
 */

public class IDORUtil {
    /**
     * SALT used for the generation of the HASH of the real item identifier
     * in order to prevent to forge it on front end side.
     */
    private static final String SALT = "[READ_IT_FROM_APP_CONFIGURATION]";

    /**
     * Compute a identifier that will be send to the front end and be used as item
     * unique identifier on client side.
     *
     * @param realItemBackendIdentifier Identifier of the item on the backend storage
     *                                  (real identifier)
     * @return A string representing the identifier to use
     * @throws UnsupportedEncodingException If string's byte cannot be obtained
     * @throws NoSuchAlgorithmException If the hashing algorithm used is not
     *                                  supported is not available
     */
    public static String computeFrontEndIdentifier(String realItemBackendIdentifier)
     throws NoSuchAlgorithmException, UnsupportedEncodingException {
        String frontEndId = null;
        if (realItemBackendIdentifier != null && !realItemBackendIdentifier.trim().isEmpty()) {
            //Prefix the value with the SALT
            String tmp = SALT + realItemBackendIdentifier;
            //Get and configure message digester
            //We use SHA1 here for the following reason even if SHA1 have now potential collision:
            //1. We do not store sensitive information, just technical ID
            //2. We want that the ID stay short but not guessable
            //3. We want that a maximum of backend storage support the algorithm used in order to compute it in selection query/request
            //If your backend storage supports SHA256 so use it instead of SHA1
            MessageDigest digester = MessageDigest.getInstance("sha1");
            //Compute the hash
            byte[] hash = digester.digest(tmp.getBytes("utf-8"));
            //Encode is in HEX
            frontEndId = DatatypeConverter.printHexBinary(hash);
        }
        return frontEndId;
    }
}
```

---
## Resources Over Web<a name="resources"></a>

- [Port Swigger - IDOR](https://portswigger.net/web-security/access-control/idor)
- [OWASP - IDOR Cheatsheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

---

## To do list<a name="to-do"></a>

[ ] Integrate the OWASP example or lab activity
