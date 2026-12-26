# Web Testing Cheatsheet

> Test only your own apps or permitted practice targets.

## Inspect

| Command | Purpose |
|---|---|
| `curl -I URL` | Response headers |
| `curl -v URL` | Request and response details |
| `curl -s URL/robots.txt` | Read crawler rules |

## Checklist

| Area | What to check | Fix |
|---|---|---|
| Input handling | Is input mixed into SQL queries? | Parameterized queries |
| Output | Is user input shown without encoding? | Context-aware output encoding |
| Cookies | Are `Secure`, `HttpOnly`, `SameSite` set? | Set the flags |
| Access control | Can one user read another's data? | Server-side authorization checks |
| CORS | Are unknown origins trusted? | Strict allow-list |
| Headers | Is `Content-Security-Policy` present? | Add a suitable policy |

Reference: [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
