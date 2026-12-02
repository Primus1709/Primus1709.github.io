# Pratham Poptani — Portfolio

A static portfolio focused on Linux, infrastructure, IT support and software development. Uses WebTUI CSS 0.1.10, Catppuccin Mocha theme 0.0.5, JetBrains Mono and local fallback styles. No build step or JavaScript framework.

Live site: https://prathampoptani.com

## Preview

```bash
python -m http.server 8000
```

Open http://localhost:8000. WebTUI and the optional web font are loaded from CDNs; local styles provide a fallback. The resume page has a print/save-as-PDF button. The public resume deliberately omits the personal phone number.

## Deploy

Copy `index.html`, `styles.css`, `script.js`, `resume.html` and `README.md` into the existing GitHub Pages repository. Keep `CNAME`, and any unrelated pages, intact. Review `git diff` before committing and pushing. The site requires no package installation.

## Projects

- Self-hosted Linux infrastructure (Debian, Docker Compose, Nginx, DNS, TLS, Tailscale)
- [GraphLab](https://github.com/Primus1709/GraphLab)
- [Aperture](https://github.com/AayushCS/Aperture)
- Personal Linux workflows

Architecture diagram is illustrative and intentionally omits private endpoints. No live server status is claimed.
