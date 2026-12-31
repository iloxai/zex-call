# ZEX Call

SIP web phone for **https://www.sip.zexibo.com**. English only, ili.bd pink
`#D81B60`, clean white, custom line icons, generous spacing on phone, tablet
and desktop.

## Admin login

The web phone opens behind an admin login. On the first visit in a browser,
the owner creates the admin username and password (no default credentials
exist). The password is stored only as a salted PBKDF2-SHA-256 hash (210,000
iterations, random salt) in that browser's local storage, never in plain
text and never sent anywhere. A session in sessionStorage keeps the owner
signed in for up to 12 hours in that tab; Log out locks the page again, and
Settings has Change password (current password required). Five wrong tries
lock sign-in for 30 seconds. There is no password recovery: forgetting it
means clearing the site's browser data, which also removes the saved SIP
accounts, so keep the password safe.

Honest limit: this is a static site, so the login is a client-side gate, not
server security. It stops casual visitors opening the phone in that browser,
but anyone who can read the browser profile or the page source can get past
it, and each browser creates its own admin login. For real protection put
server-side authentication in front, for example:

- Cloudflare Access in front of `www.sip.zexibo.com` (needs the DNS records
  proxied through Cloudflare, which changes the DNS-only setup below), or
- Vercel Deployment Protection / password protection on the project (paid
  plan feature), or
- a small server or edge function that checks credentials on the server and
  sets an httpOnly session cookie before serving the page.

Even then, SIP account passwords remain in the visitor's browser storage, as
described below.

## What is inside

- Dialer with DTMF tones, keyboard dialing, voice and video call entry
- In-call controls that work on live calls: mute, hold, keypad, blind
  transfer, camera on/off, end call. Incoming calls ring in the page with
  Answer and Decline buttons
- Many SIP accounts: add, edit, delete, choose the active line (name, display
  name, username, password, server, WSS server, outbound proxy, port,
  UDP/TCP/TLS/WSS transport, caller ID)
- Smooth account setup: forgiving input (a pasted `1001@sip.example.com` or
  `ws://...` address is cleaned up), inline errors under the exact field,
  duplicate detection, show/hide password, and a "Fill from server name"
  button that drafts the usual `wss://server:8089/ws` address
- Clear line status everywhere: No account, Not registered, Registering,
  Registered, or Registration failed with the reason and a Retry button.
  Saving an account registers it straight away, and a returning visit
  re-registers the active line. Registration state is never stored, so the
  page can never claim "Registered" when it is not
- Real browser calling with JsSIP over secure WebSocket (WSS) and WebRTC,
  when the account has a WSS server and registration succeeds. The JsSIP
  library loads in the background, so the page itself never waits on it
- No demo or sample data: the phone starts clean, and calling needs a real
  registered SIP account. Messages written while unregistered are saved as
  clearly labelled drafts, never silently sent
- Contacts with search, favourites for Quick call, add, edit and delete
- Call history with CSV export and clear, incoming and outgoing
- SIP messages: real sending and receiving while registered, drafts otherwise
- Team extensions from contacts. Presence, BLF, shared-line pickup and call
  queues need PBX support and are honestly shown as not connected yet
- Provisioning code for fast account setup on another phone (password not
  included)
- Settings that work: do not disturb, auto answer, STUN on/off, plus honest
  information cards for codecs, encryption and network limits, and a
  Clear all saved data button (also removes the admin login)

Accounts, contacts, history, messages and settings are saved in the visitor's
own browser (localStorage), including passwords. Anyone with that browser
profile can read them, so shared computers should use Clear all saved data.
Passwords are sent only to the SIP server the user entered, during
registration.

## Honest limit

A browser can only register to a SIP server over secure WebSocket (WSS).
A plain UDP/TCP/TLS SIP account (for example a typical provider account)
cannot register directly from a web page. For live calling, point the
account's WSS field at a WebSocket SIP endpoint, for example Asterisk,
FreeSWITCH, Kamailio with WebSocket, or a provider WSS gateway. Without WSS
the account is saved, but no call starts until it registers over WSS, and
the page says so instead of pretending.

`www.sip.zexibo.com` hosts only this web phone page. It is not a SIP server;
the SIP server is whatever PBX or provider address the user enters.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080

## Deploy on www.sip.zexibo.com (Vercel)

This is a static site. No build step. `vercel.json` already carries the
security headers and the redirect from `sip.zexibo.com` to
`www.sip.zexibo.com`, and `index.html` carries the canonical and Open Graph
URLs for `https://www.sip.zexibo.com/`.

### Step 1: Create the Vercel project

1. In Vercel, click Add New, then Project, and import this GitHub repository.
2. Framework preset: Other. Build command: none (leave empty).
   Output directory: `.` (the repository root).
3. Click Deploy and wait for the deployment to finish.

### Step 2: Add both domains in Vercel

1. Open the project, then Settings, then Domains.
2. Add `www.sip.zexibo.com`.
3. Add `sip.zexibo.com` as well. Both must be on the project so the
   `sip.zexibo.com` to `www.sip.zexibo.com` redirect in `vercel.json` works.
4. Vercel shows the exact DNS record it wants for each domain. Use the value
   Vercel shows; it is normally `cname.vercel-dns.com`, but newer projects
   can be given a project-specific value. Copy it character for character.

### Step 3: Add the DNS records (where zexibo.com DNS is managed)

Add these two records in the `zexibo.com` DNS zone. Nothing else changes.

| Type  | Name      | Value                          | TTL  |
|-------|-----------|--------------------------------|------|
| CNAME | `www.sip` | the value Vercel shows         | Auto |
| CNAME | `sip`     | the same value Vercel shows    | Auto |

Notes:

- If the zone is on Cloudflare, set both records to DNS only (grey cloud,
  proxy off). With the proxy on, Vercel cannot verify the domain or issue
  the HTTPS certificate.
- Do not add A or AAAA records for `sip` or `www.sip`; the CNAME is the
  record Vercel verifies.
- If a record with the same name already exists, edit that record instead of
  adding a second one.

### Step 4: Verify and test

1. Back in Vercel, Settings, Domains: both domains should turn Valid and
   HTTPS is issued automatically. DNS can take a few minutes to a few hours.
2. Open https://www.sip.zexibo.com and check the page loads with the lock
   icon. HTTPS is required for microphone, camera and WSS calling.
3. Open https://sip.zexibo.com and check it redirects to
   https://www.sip.zexibo.com.
4. On a phone, open the site, create the admin login on first visit, add a
   SIP account with a WSS server and confirm the status goes Registering,
   then Registered, then make one test call.

## Files

- `index.html` - the whole web system (HTML, CSS, JavaScript, custom icons)
- `assets/logo.svg` - logo and favicon
- `vercel.json` - Vercel headers and the sip to www.sip redirect

Developed by Md Mumitul Islam Mumit. Live at https://www.sip.zexibo.com.

## Gateway for UDP provider accounts

Browsers cannot register a plain UDP SIP account. The `gateway/` folder
solves that with a free Asterisk + Caddy server you run on a small VPS:
the gateway registers your UDP provider account on the server, and this
web phone registers to the gateway over WSS. In Settings, Network,
**Gateway WSS**, save `wss://gw.sip.zexibo.com/ws` (your gateway domain),
then **Add gateway line** and enter the gateway password. Full deploy
guide, firewall ports and troubleshooting: `gateway/README.md`.
The provider password stays in `gateway/.env` on the server only.
