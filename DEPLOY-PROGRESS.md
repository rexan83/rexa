# Rexa Panel — server deployment
- [x] Locate project and SSH launcher.
- [x] SSH verified. Node 22, systemd. Matched dining-panel + dining-run.timer and food-bot by working directory.
- [x] All four units inactive. Restore with `systemctl enable --now dining-panel.service dining-run.timer` and `systemctl enable --now food-bot.service`. dining-run.service is static, timer-triggered.
- [x] Installed Rexa 1.12.1 at /opt/rexa; dependencies installed, data directory /var/lib/rexa created.
- [x] Enabled rexa-panel.service; /opt/rexa/loopback.cjs limits listener to 127.0.0.1:8080. Health HTTP 200, setup page and both engines verified.
- [x] Desktop Rexa Panel.bat SSH forwarding tested: HTTP 200 at http://127.0.0.1:18080/rexa. Keep window open. Rexa active/enabled, Dining and Food Bot inactive, auto-start off. Initial deployment was private.

## Public IP access
- [x] Checked server address, current HTTPS service and setup form.
- [x] Completed one-time setup over SSH; login page confirmed. No password override in service.
- [x] Backed up Caddyfile, configured HTTP validation and received a Let's Encrypt IP certificate.
- [x] rexa-cert.timer enabled; renewal check succeeded. Caddy proxies HTTPS to loopback. Desktop direct HTTPS verified: /rexa redirected to login (200); /healthz returned ok (200).
