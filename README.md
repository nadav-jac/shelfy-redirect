# Shelfy Redirect

A Home Assistant custom integration that provides **stable QR code URLs** for the [Shelfy add-on](https://github.com/nadav-jac/Shelfy).

---

## Why this integration exists

The Shelfy add-on serves its web UI through Home Assistant ingress. Raw ingress URLs look like:

```
https://xxx.ui.nabu.casa/api/hassio_ingress/<dynamic-token>/scan/container/<qr-token>
```

The `<dynamic-token>` part **changes every time the add-on is reinstalled**. If you print a QR code on a physical box label today, it will break after any reinstall.

This integration registers a **stable, permanent route** on Home Assistant's own HTTP server:

```
/shelfy/scan/container/<qr-token>
```

When a phone scans the label, HA looks up the current Shelfy ingress URL and redirects there — so the printed label always works, regardless of reinstalls. The `<qr-token>` is stored in Shelfy's database and never changes.

---

## Installation

### Option A — HACS (recommended)

1. In Home Assistant → **HACS** → three-dot menu → **Custom repositories**
2. Add repository URL: `https://github.com/nadav-jac/shelfy-redirect`
3. Set category: **Integration**
4. Click **Add**
5. Search for **Shelfy Redirect** in HACS → **Download**

### Option B — Manual

Copy the `custom_components/shelfy_redirect/` folder from this repository into your HA config directory:

```
/config/custom_components/shelfy_redirect/
```

Via SSH or Samba:
```bash
# from your development machine
scp -r custom_components/shelfy_redirect root@homeassistant:/config/custom_components/
```

---

## Configuration

Add to `/config/configuration.yaml`:

```yaml
shelfy_redirect:
```

Then **restart Home Assistant** (Settings → System → Restart).

That's all. The integration registers `/shelfy/scan/container/{token}` on startup.

### Configuring the add-on slug

By default the integration looks for an add-on with slug `shelfy`. If your Home Assistant uses a different slug (some configurations prefix it), you can override it:

```yaml
shelfy_redirect:
  addon_slug: your_actual_slug
```

To find the actual slug: go to **Settings → Add-ons → Shelfy** and look at the URL in your browser's address bar — the slug is the identifier at the end.

---

## How it works

1. Shelfy generates QR codes that encode: `<ha-origin>/shelfy/scan/container/<qr-token>`
2. A phone camera scans the label and opens that URL in the default browser
3. HA routes the request to this integration
4. The integration calls the Supervisor API (`http://supervisor/addons/shelfy/info`) to get the current ingress URL
5. It issues a relative 302 redirect to `<ingress-url>/scan/container/<qr-token>`
6. The browser follows the redirect — HA ingress auth kicks in if the browser hasn't logged in yet (one-time per device)
7. The Shelfy container detail page opens with the Add Item form pre-opened

The redirect is **relative** (no host in the Location header), so the same code works for both local access (`http://homeassistant.local`) and Nabu Casa remote access (`https://xxx.ui.nabu.casa`).

### One-time browser login

HA ingress requires an active session. The first time a device scans a QR code, HA shows a login page. After logging in, the session cookie persists — subsequent scans open the app directly.

### Offline (no network)

If there is no network at all, the redirect won't work (it requires the HA server). However, if the container was previously opened in the Shelfy app while online, Shelfy's offline cache resolves the QR token locally and shows the cached data.

---

## Companion add-on

Install the Shelfy add-on from:
👉 [nadav-jac/Shelfy](https://github.com/nadav-jac/Shelfy)

Add the repository to the HA Add-on Store, install **Shelfy**, and start it. Then install this integration for stable QR URLs.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| HTTP 503 on scan | Add-on not running | Start the Shelfy add-on |
| HTTP 502 on scan | Wrong slug | Set `addon_slug` in `configuration.yaml` |
| HTTP 503 — SUPERVISOR_TOKEN not available | Not running on HA OS/Supervised | Integration requires HA OS or Supervised |
| Auth error after redirect | Browser not logged into HA | Log into HA in the phone's default browser once |

---

## Support

[GitHub Issues](https://github.com/nadav-jac/shelfy-redirect/issues)
