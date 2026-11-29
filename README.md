# Hi, I'm Tobi 👋

CS junior at Colgate University (May 2028). I'm aiming at **application security and security tooling**, with solid software engineering underneath. I build things, then try to break them and fix them.

[LinkedIn](https://linkedin.com/in/tobi-onabanjo) · [tonabanjo@colgate.edu](mailto:tonabanjo@colgate.edu)

---

## What I'm working on

### [SAST Tool](https://github.com/verdxnt/sast-tool): 
### A taint analyzer for Python/Flask
Finds vulnerabilities by tracing user input (source) to dangerous calls (sink) using Python's `ast` module.

- **Done:** hand-traced 4 source-to-sink chains in we45's vulnerable Flask app (SQL injection, unsafe YAML load, 2 template injections) as an answer key.
- **Done:** ran Bandit and Semgrep on the first 3 chains as baselines. Bandit found 1, Semgrep found 3 (one app, default rules).
- **Done:** route discovery with unit tests against vulnerable/safe code pairs.
- **Next:** source-to-sink propagation, then measure it against the answer key.

### [PortSwigger AppSec Lab](https://github.com/verdxnt/portswigger-appsec-lab)
My evidence of learning web vulnerabilities. For each class I write a tiny Flask route with the bug, an exploit test that fails on it, and the fix. Classes get added as I finish them, starting with SQL injection, access control, and path traversal. I finished PortSwigger's Server-side Apprentice path (52 items, 15 labs) and am now going deeper on each topic.

### [we45 source-to-sink tracing](https://github.com/verdxnt/flask-source-to-sink)
Practice repo for the hand-tracing above, including a patch for one of the template injections. It's separate from the SAST tool and feeds it test cases.

### InTrack *(in progress)*
A Gmail-connected tool that groups related emails into one thread and tracks how things develop, starting with internship applications. The hard part is making an LLM connect the right emails to the right thread.

---

## Other projects

- **[DLMC Video Downloader](https://github.com/verdxnt/media-downloader-threat-model):** multi-user Flask app for Colgate ITS. I threat-modeled it, found 14 vulnerabilities, and fixed them with regression tests. The code is private; the threat model is public.
- **[Tabby](https://github.com/verdxnt/Tabby):** bill-splitting app built at Hack Knight (Next.js, Gemini). [Devpost](https://devpost.com/software/tabby-qvt9yp)
- **DLMC Remote Print System:** Flask submission system for 5 networked 3D printers *(private, in progress)*

--- 
## Current Open source Contributions:
None as of now. Soon  tho ;)
---

## Skills

**Languages:** Python, JavaScript, TypeScript, Java, HTML/CSS

**Backend:** Flask, Next.js, Node.js, Jinja2, REST APIs, OAuth2, PostgreSQL

**Tools:** Linux, Git/GitHub, GitHub Actions, Docker, Burp Suite, Semgrep, Bandit, pytest

**Security:** threat modeling, secure code review, OWASP Top 10

## Currently learning

Taint analysis, deeper PortSwigger topics (SQLi, access control, SSRF, auth), OWASP Top 10 for LLM Applications (2025), and networking fundamentals with Wireshark.
