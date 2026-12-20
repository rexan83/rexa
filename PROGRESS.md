# Deploy app.sbmu2.online -> 143.14.59.131

- [x] DNS record app -> 143.14.59.131 (user, proxied)
- [x] Check SSH + server state (Ubuntu, ufw inactive, no containers)
- [x] Install Docker (29.10.1)
- [x] Upload project (/root/rexa)
- [x] Build image (rexa:latest)
- [x] Run container (DOMAIN=app.sbmu2.online, -p 80:8080, -v /root/rexa-data:/data) — healthy, local 302
- [x] Test https://app.sbmu2.online/rexa (via Cloudflare 302 -> /rexa/login)

# Deploy api.sbmu2.online -> 31.56.204.193 (replace old Rexa)

- [x] DNS api -> proxied via Cloudflare (verified 104.21.62.140)
- [x] Inspect server (old container rexa on :8080, Caddy on :80/:8443 for sol-panel)
- [x] Backup old data (/root/rexa-data-final-backup-20261209-1857.tgz), removed old container + /root/Rexa + old images
- [x] Upload new project to /root/rexa
- [x] Build image rexa:latest
- [x] Run container (DOMAIN=api.sbmu2.online, 127.0.0.1:8080, -v /root/rexa-data:/data)
- [x] Caddy: api.sbmu2.online -> 127.0.0.1:8080
- [x] Test https://api.sbmu2.online/rexa (local 302, via Cloudflare 302)
