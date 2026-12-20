**English** | [Русский](README.ru.md)

# web-week1: “Break Your Page”

A mini-project for learning about web security. The `login_vulnerable.html` page was intentionally designed with four vulnerabilities, which were then identified, reproduced, and documented in the format of a penetration tester’s report. Some of these vulnerabilities were fixed on the client side, while others require a server-side fix.

> **Warning.** This page is intentionally vulnerable. Run it only locally (127.0.0.1) and do not publish it on the Internet.

## Vulnerabilities found

| # | Vulnerability | Fixed on the client side |
|---|---|---|
| 1 | Password disclosure in an HTML comment | Yes |
| 2 | XSS via `innerHTML` | Yes |
| 3 | Bypassing the JavaScript password length check | No (needs to be verified on the server) |
| 4 | Manipulating the hidden `role` field | No (the role is determined by the server) |

Details, steps to reproduce, evidence, and recommendations: [REPORT.md](REPORT.md).

## Files

| File | Purpose |
|---|---|
| `login_vulnerable.html` | Vulnerable version |
| `login.html` | Version with fixes that can be applied on the client side |
| `styles.css` | Page styles |
| `REPORT.md` | Test report (in English) |
| `REPORT.ru.md` | Test report (in Russian) |
| `screenshots/` | Screenshots as evidence for the report |

## How to reproduce the vulnerabilities

You'll need Python 3, `nc` (on Fedora, the `nmap-ncat` package), and `curl`.

```bash
git clone https://github.com/edmur-sec/web-week1.git
cd web-week1

# Terminal 1: web server running only on localhost
python3 -m http.server 8000 --bind 127.0.0.1

# Terminal 2: a listener that receives data from an HTML form
nc -lk 127.0.0.1 9000
```

Open `http://127.0.0.1:8000/login_vulnerable.html` in your browser and follow the steps in the report. The form data is sent to `127.0.0.1:9000` and displayed in the terminal running the listener.

## Tools

Fedora Linux, Chrome DevTools, `curl`, `grep`, `nc`, `python3 -m http.server`, Git.
