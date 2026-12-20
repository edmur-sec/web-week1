**English** | [Русский](REPORT.ru.md)

# Vulnerability Testing on a Personal Website

**Report on the “Break Your Page” Project**

| | |
|---|---|
| **Date** | December 20, 2026 |
| **Author** | Edmur_Ross |
| **System under test** | Local training page `login_vulnerable.html` |
| **Test environment address** | `http://127.0.0.1:8000/login_vulnerable.html` (data from the HTML form is received at `127.0.0.1:9000`) |
| **Environment** | Fedora Linux, Chrome, `python3 -m http.server`, `nc`, `curl` |
| **Method** | Manual testing; the author knows the page's source code |
| **Scope of work** | Only the local test environment at 127.0.0.1; external systems were not affected |

---

## Brief summary

Manual testing was performed on the local training page `login_vulnerable.html`. Four vulnerabilities were identified: password disclosure in an HTML comment, XSS via `innerHTML`, bypass of client-side password length validation, and manipulation of the hidden `role` field. Vulnerabilities 1 and 2 were resolved on the client side. Vulnerabilities 3 and 4 cannot be mitigated using client-side measures and require server-side protection.

| # | Vulnerability | Location | Severity |
|---|---|---|---|
| 1 | Password disclosure in an HTML comment | `login_vulnerable.html`, line 46 | High |
| 2 | XSS via `innerHTML` | `login_vulnerable.html`, line 65 | Medium |
| 3 | Bypassing the JavaScript password length check | `login_vulnerable.html`, lines 61–64 | Low |
| 4 | Manipulating the hidden `role` field | `login_vulnerable.html`, line 14 | High |

---

## 1. Password disclosure in an HTML comment

**Severity:** High. The current password is accessible to any visitor without logging in.

### What was found and where

In line 46, an HTML comment contains the password in plain text. The comment is sent to the client along with the page and is visible without logging in or registering.

### Steps to reproduce the vulnerability

1. View the page's source code (`Ctrl+U`) or open the Inspector (`F12`) and find the comment.
2. The same from the terminal:

```bash
curl -s http://127.0.0.1:8000/login_vulnerable.html | grep -n '<!--'
```

3. The password you found can be used to log in.

### Evidence

![A comment with a password in the page's source code](screenshots/01-comment-leak.png)

### Impact on security

Any visitor receives login credentials and access to the features associated with that account. If the password is used on other services, the compromise extends to those services as well.

### How to fix it

Delete the comment. Do not include credentials, keys, or other confidential information in client code—including in comments—and review the source code before publishing. If a password is exposed, consider it compromised and change it.

---

## 2. XSS via `innerHTML`

**Severity:** Medium. In the current implementation, the payload is entered by the user (self-XSS). If data is received from an external source, the severity increases to High.

### What was found and where

The value of the name field is inserted into the greeting via `innerHTML` (line 65) without escaping and is interpreted as HTML. The `<script>` tags inserted in this way are not executed; however, the event handlers in the attributes (`onerror`) are executed.

### Steps to reproduce the vulnerability

1. Test HTML rendering: enter `<b>test</b>` in the username field and a password of 8 or more characters. The text will appear in bold.
2. Run your own JavaScript: enter `<img src=x onerror=alert(1)>`. An `alert` window appears.

### Evidence

![Executing alert(1) via the name field](screenshots/02-xss-alert.png)

After the fix, the same payload is displayed as plain text:

![After the correction, the same payload is displayed as text](screenshots/02-xss-fixed.png)

### Impact on security

If the output data comes from an external source (URL parameters, comments, user profiles), malicious code is executed in each visitor’s browser. This could lead to session hijacking, page content tampering, redirection to third-party resources, and phishing. In the current implementation, there is no delivery vector.

### How to fix it

In `login.html`, `innerHTML` has been replaced with `textContent`: user data is displayed as text rather than as markup. If you need to display the markup, use a sanitizer such as DOMPurify.

---

## 3. Bypassing the JavaScript password length check

**Severity:** Low. This check is of a supplementary nature. The risk increases if there is no server-side validation and no limit on the number of attempts.

### What was found and where

The password length check (lines 61–64) is performed by JavaScript in the browser. A request sent directly via `curl` does not go through the browser, so the check is not applied.

### Steps to reproduce the vulnerability

1. The browser does not send passwords shorter than 8 characters.
2. Direct request, without a browser:

```bash
curl -m 3 -d 'username=test&password=123&role=user' http://127.0.0.1:9000/login
```

3. The `nc` listener accepted a request with a 3-character password. The minimum length requirement (8 characters) was not enforced.

### Evidence

![The request with a 3-character password was accepted by the listener](screenshots/03-js-bypass.png)

### Impact on security

Without server-side verification, password policies cannot be enforced, and client-side restrictions do not prevent automated requests. Combined with the lack of an attempt limit and protection against bots, this makes it easier to carry out brute-force attacks and credential stuffing.

### How to fix it

Keep client-side verification solely as a convenience for the user. Perform mandatory verification and limit the number of attempts on the server (see “General conclusion”).

---

## 4. Manipulating the hidden `role` field

**Severity:** High, provided that the server uses the submitted value to determine permissions.

### What was found and where

The form contains a hidden `role` field with the value `user` (line 14). A field with the `hidden` type is simply not displayed in the user interface: its value is visible in the source code and in the Inspector, can be edited by the user, and can be set arbitrarily in a request sent directly.

### Steps to reproduce the vulnerability

1. Using the Inspector: find `<input type="hidden" name="role" value="user">`, replace `user` with `admin`, and submit the form.
2. Using curl:

```bash
curl -m 3 -d 'username=test&password=12345678&role=admin' http://127.0.0.1:9000/login
```

3. In both cases, the `nc` listener accepted a request with the value `role=admin`.

### Evidence

![Changing the "role" value in the Inspector](screenshots/04-role-inspector.png)

![A request with role=admin was received by the listener](screenshots/04-role-nc.png)

### Impact on security

If the server determines permissions based on the value provided, a user can assign any role to themselves (privilege escalation) and gain access to administrator functions.

### How to fix it

Do not accept the role from the client. Determine it on the server based on the user's session. Store only the session ID in the cookie, with the `HttpOnly`, `Secure`, and `SameSite` flags.

---

## Changes to `login.html`

| Vulnerability | Fixed on the client side | Verification after the fix |
|---|---|---|
| 1. Password disclosure | Yes | There are no comments in the source code; `curl -s ... \| grep -c '<!--'` returned `0`. |
| 2. XSS via `innerHTML` | Yes | The payload `<img src=x onerror=alert(1)>` is displayed as text; `alert` is not triggered, and there is no `GET /x` request in the server log. |
| 3. Bypassing the JS check | No | Not applicable |
| 4. Manipulating the `role` field | No | Not applicable |

## General conclusion

Vulnerabilities 3 and 4 share a common cause: the browser and the data it sends are under the user’s control, so client-side validations and submitted values cannot be trusted. They cannot be mitigated using client-side measures: password validation, limiting the number of attempts, and role determination must be performed on the server, which should not accept these values from the request at face value. The server-side component will be implemented in the following stages of the course (SQL, Flask).

## Repository files

- `login_vulnerable.html` - the vulnerable version on which the vulnerabilities were reproduced
- `login.html` - fixed version (only vulnerabilities that can be addressed on the client side have been fixed)
- `screenshots/` - supporting evidence for the sections of the report
- `REPORT.md` - this report
- `REPORT.ru.md` - Russian version of the report

> **Disclaimer.** This page is intentionally vulnerable and is intended solely for educational purposes in a local test environment. Do not use it in a production environment.
