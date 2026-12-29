# ZEX Call

Advanced SIP web phone. English only, ili.bd pink `#D81B60`, clean white,
generous spacing on phone, tablet and desktop.

## What is inside

- Dialer with DTMF tones, keyboard dialing, voice and video call entry
- In-call controls: mute, hold, speaker, keypad, blind and attended
  transfer, conference, call park, recording, video, end call
- Many SIP accounts: add, edit, delete, choose the active line
  (name, display name, username, password, server, WSS server, outbound
  proxy, port, UDP/TCP/TLS/WSS transport, caller ID)
- Real browser calling with JsSIP over secure WebSocket (WSS) and WebRTC,
  when the account has a WSS server and registration succeeds
- Demo line that works instantly with no account
- Contacts with presence, search, one-tap call and message
- Call history with CSV export and clear
- SIP messages and visual voicemail inbox
- Team presence / BLF list, shared-line pickup, call queue agent switches
- QR provisioning code for fast account setup
- Settings: do not disturb, call forwarding, record all calls, Bluetooth,
  auto answer, codec priority (Opus, G.722, G.711, G.729), TLS, SRTP,
  ZRTP, hide caller ID, STUN, outbound proxy, keep alive

Accounts, contacts, history and settings are saved in the visitor's own
browser (localStorage). Passwords are never sent anywhere except the SIP
server the user entered, during registration.

## Honest limit

A browser can only register to a SIP server over secure WebSocket (WSS).
A plain UDP/TCP SIP account (for example a typical provider account)
cannot register directly from a web page. For live calling, point the
account's WSS field at a WebSocket SIP endpoint, for example Asterisk,
FreeSWITCH, Kamailio with WebSocket, or a provider WSS gateway. Without
WSS the app still works fully in demo mode.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080

## Deploy on your live domain

This is a static site. No build step.

### Option 1: Vercel

1. Import this GitHub repository in Vercel (Add New, Project, Import).
2. Framework preset: Other. Build command: none. Output directory: `.`
3. Deploy, then open Project, Settings, Domains.
4. Add your domain, for example `call.yourdomain.com`.
5. At your DNS provider add the record Vercel shows you
   (usually a CNAME to `cname.vercel-dns.com`).
6. Wait for DNS, then open the domain. HTTPS is automatic.
   HTTPS is required for microphone, camera and WSS calling.

### Option 2: Cloudflare Pages

1. Workers and Pages, Create, Pages, Connect to Git, pick this repository.
2. Build command: none. Build output directory: `/`
3. Deploy, then Custom domains, add your domain and follow the DNS step.

### Option 3: Any web host

Upload `index.html` and the `assets` folder to the domain's web root.
Keep HTTPS on, otherwise the browser blocks microphone and camera.

## Files

- `index.html` - the whole web system (HTML, CSS, JavaScript)
- `assets/logo.svg` - logo and favicon
- `vercel.json` - static hosting headers for Vercel

Private repository. Not for public distribution.
