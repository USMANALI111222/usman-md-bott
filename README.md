# 🤖 USMAN-MD v3 — Railway Deploy

## Deploy on Railway

1. Go to https://railway.app → New Project → Deploy from GitHub
2. Upload this folder OR connect GitHub repo
3. Railway auto-detects Node.js and runs `npm start`
4. After deploy, open the Railway URL in browser
5. Enter your WhatsApp number (with country code, e.g. `923001234567`)
6. Copy the pairing code shown
7. In WhatsApp: **Linked Devices → Link a Device → Link with phone number instead**
8. Enter the code → Bot connects!

## Environment Variables (optional)
Set in Railway dashboard → Variables:
- `PORT` — auto set by Railway, don't change
- `OWNER_NUMBER` — your number (if not hardcoded in config.js)

## Files
- `index.js` — Main bot + web pairing server
- `config.js` — Bot settings (owner number, prefix, etc.)
- `auth_info_baileys/` — Created after pairing (auto)

## Commands
Prefix: `.` (dot)
- `.menu` — Show all commands
- `.alive` — Check bot status
- `.ping` — Check speed
