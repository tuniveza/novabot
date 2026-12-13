# NovaBot

The AI chat assistant built for [Novacane Studios](https://novacane.co.uk).\
Novacane Studios is a recording studio in London.\
NovaBot runs on Cloudflare Workers.\
It answers questions with Claude (Anthropic).\
It sits on the studio's Squarespace website as a chat widget.

This public copy has placeholders for the studio's account details.\
It also has a **sandbox**.\
With it you can run NovaBot on your own computer, with no accounts.

## What it does

- **Chat widget** (`public/novabot.js`, `public/novabot.css`):\
  A themed chat panel.\
  It opens after the page loads.\
  It tucks out of the way of buttons and forms.\
  It remembers the conversation across pages.\
  It has a "Keep chat closed" switch.\
  Optional voice: speak to it (Whisper).\
  Hear its replies in the browser's voice or MeloTTS.
- **Answers** (`src/index.js`):\
  Claude answers from the studio's own information.\
  That means its prices, policies and booking rules.\
  Every link it gives is checked.\
  Anything made up is replaced with a real link.
- **Booking links and free times** (`src/booking.js`):\
  NovaBot reads the studio's *public* Acuity booking page.\
  It needs no login and only reads.\
  From it, NovaBot gets the session types and free times.\
  Visitors get a link that opens the right session.\
  If they picked a time, the link has it selected.
- **Enquiries** (`src/enquiries.js`):\
  NovaBot can take an enquiry in the chat.\
  It shows the visitor a summary.\
  Once they confirm, it sends it to the team.\
  It's saved to the admin page and can be emailed (Resend).
- **Admin pages** (`src/admin.js`): password-protected tabs.\
  Enquiries, conversations and referral codes.\
  Conversations are kept for 90 days.
- **Safety**: each visitor has rate limits.\
  Only allowed websites can use the chat.\
  Enquiries have spam limits.\
  IP addresses are stored only as a hash.

## Try it on your computer (sandbox)

You need [Node.js](https://nodejs.org) 20 or newer.\
No Cloudflare, Claude or Acuity account is needed.

```sh
git clone https://github.com/tuniveza/novabot.git
cd novabot
npm install
npm run sandbox:setup   # creates .dev.vars and a local database
npm run sandbox         # starts it at http://localhost:8787
```

Open <http://localhost:8787>.\
It is a pretend website with the chat widget on it.

- **Everything stays on your computer.**\
  The sandbox has its own local database.\
  It can't reach any live NovaBot, database or calendar.
- **Without an AI key**, the replies are stand-ins.\
  They are clearly labelled.\
  So you can try the widget, enquiries and admin for free.
- **For real answers**, put your own Claude API key in `.dev.vars`.\
  Write it as `ANTHROPIC_API_KEY=...`, then restart.\
  Keys are at [console.anthropic.com](https://console.anthropic.com).\
  That uses your own Anthropic account.
- **Admin pages**: <http://localhost:8787/admin>\
  Any username works.\
  The password is `sandbox`, set in `.dev.vars`.
- **Voice**: speech uses your browser's own voice.\
  The microphone needs Cloudflare Workers AI.\
  So the microphone isn't available in the sandbox.
- Booking links and free times use a placeholder Acuity account.\
  So they fall back to the general booking link.

`.dev.vars` is in `.gitignore`: your keys never get committed.

## Tests

```sh
npm test
```

84 tests, fully offline.\
They use a local database.\
They use fake versions of Claude, Acuity and Resend.

## Running your own copy

1. Log in to Cloudflare: `npx wrangler login`
2. Create the database: `npx wrangler d1 create novabot`\
   Put its `database_id` in `wrangler.jsonc`.\
   Then run `npx wrangler d1 migrations apply novabot --remote`
3. Add the secrets.\
   They're stored in Cloudflare, never in the code:
   ```sh
   npx wrangler secret put ANTHROPIC_API_KEY
   npx wrangler secret put ADMIN_PASSWORD
   ```
   Optional, for enquiry emails:\
   `RESEND_API_KEY` and `ENQUIRY_EMAIL_TO`.\
   Optional, for referral tracking:\
   `ACUITY_USER_ID` and `ACUITY_API_KEY`.\
   Referral tracking needs Acuity's Powerhouse plan.
4. Replace the placeholders with your own details:
   - `src/index.js`:\
     `BOOKING_LINK`, `ENQUIRY_LINK`, `WHATSAPP_NUMBER`.\
     `WHATSAPP_LINK` and `ALLOWED_ORIGINS`.\
     The studio information in `STUDIO_INFO`.
   - `src/booking.js`: `ACUITY_OWNER`.\
     It is the number after `owner=`.\
     Find it in your Acuity booking page's address.
   - `public/novabot.js`:\
     `LIVE_WORKER_URL`, `BOOKING_LINK`, `PRIVACY_LINK`.
5. Deploy: `npm run deploy`.\
   Then add the widget to your website.\
   See [README-SQUARESPACE.md](README-SQUARESPACE.md).

More detail:

- [README-ENQUIRIES.md](README-ENQUIRIES.md):\
  enquiries, booking links, free times, chat log.
- [README-REFERRALS.md](README-REFERRALS.md): referral codes.
- [PRIVACY-POLICY-NOVABOT.md](PRIVACY-POLICY-NOVABOT.md):\
  privacy policy wording.

## Project layout

```
public/          the chat widget (served by the Worker)
src/index.js     the Worker: chat, voice, routes, NovaBot's instructions
src/booking.js   session types, booking links, free times (public Acuity page)
src/enquiries.js enquiries, enquiry emails, chat log
src/admin.js     admin pages
src/referrals.js referral tracking (Acuity API)
migrations/      database tables
test/            tests
scripts/         sandbox setup
```
