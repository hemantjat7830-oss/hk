# Hanuman Dhaba – Secure Real-Time Ordering (OMS)

## Run
    npm install
    OWNER_PIN="choose-a-strong-pin" PORT=3000 npm start
Open http://localhost:3000  ·  Owner login: double-click the emblem or open `/?staff=1`.

## Go live (internet)
Deploy to any Node host (Render, Railway, VPS) behind HTTPS and set:
- `NODE_ENV=production`  (secure cookies, HSTS, proxy trust)
- `OWNER_PIN`            (6+ characters, never put in code)
- `PUBLIC_URL`           (e.g. https://order.yourdhaba.in)
- `DATA_FILE`            (path on a persistent disk, default ./data/state.json)

## Customer enabling (per table)
Owner → QR tab: **Enable / Disable Customer Ordering** per table, and **New QR Key** to
invalidate a leaked/old printed QR. Customers can only order via their table's secret QR link,
and only while the table is enabled.

## Security built in
- Owner PIN stored as scrypt hash on the server; 5 wrong tries = 5‑min lockout + rate limit
- HttpOnly, SameSite=Strict, (Secure in prod) session cookie, 12h expiry
- Server recalculates all prices/GST; client prices are ignored; qty/length/notes validated
- Secret per-table QR keys; guests only receive their own table's orders over WebSocket
- CSRF protection (same-origin + custom header), CSP with nonces, Helmet headers, 20 KB body cap
- Per-IP rate limits on orders/reviews; WebSocket origin check, heartbeat, payload cap
