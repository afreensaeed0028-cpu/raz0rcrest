# Deploying TenderIQ to Vercel (no Node.js needed on your computer)

Vercel builds the app in the cloud. You only need a GitHub account, a Vercel account, and your API keys.

## 1. Put the code on GitHub
1. Unzip `tenderiq-vercel.zip` on your computer.
2. Go to github.com -> **New repository** -> name it `tenderiq` -> keep it **Private** -> Create.
3. On the empty repo page click **uploading an existing file**.
4. Open the unzipped folder and drag **everything inside it** (the `api` and `src` folders, `index.html`, `package.json`, `vite.config.js`, `vercel.json`, `.gitignore`, `.env.example`) into the browser. Use Chrome or Edge so folders upload with their contents.
5. Click **Commit changes**.

Check on GitHub that you can see `api/chat.js`, `api/whatsapp.js` and `src/App.jsx`. Do not upload a `.env` file with real keys.

## 2. Import into Vercel
1. Go to vercel.com -> sign up with GitHub.
2. **Add New -> Project** -> pick the `tenderiq` repo -> **Import**.
3. Vercel detects **Vite** automatically. Leave build settings as they are.
4. Before clicking Deploy, open **Environment Variables** and add:

| Name | Value |
|---|---|
| `ANTHROPIC_API_KEY` | your key from console.anthropic.com |
| `TWILIO_ACCOUNT_SID` | from console.twilio.com |
| `TWILIO_AUTH_TOKEN` | from console.twilio.com |
| `TWILIO_WHATSAPP_FROM` | `whatsapp:+14155238886` (Twilio sandbox number) |

5. Click **Deploy**. In about a minute you get a URL like `tenderiq-xyz.vercel.app`.

If you add or change a variable after the first deploy, go to **Deployments -> ... -> Redeploy**. Variables only apply to new deployments.

## 3. Set up the Twilio WhatsApp sandbox
1. twilio.com -> **Messaging -> Try it out -> Send a WhatsApp message**.
2. It shows a sandbox number (usually +1 415 523 8886) and a join code like `join happy-tiger`.
3. From the phone you want alerts on, send that exact join code to the sandbox number on WhatsApp. Wait for Twilio's confirmation reply.
4. The sandbox membership expires after 72 hours; send the join code again when it does.

## 4. Live test checklist
1. Open your Vercel URL and finish onboarding (the typing bug is fixed).
2. **AI chat:** click the round button bottom-right, ask "What documents do I need to bid on PPRA tenders?" You should get an answer in a few seconds.
3. **Eligibility:** go to Tenders, click a tender, click **Analyse with AI**. It pastes the tender into the chat; press Enter.
4. **WhatsApp:** go to Alerts -> Channels, enter your number as `+92 300 1234567`, click **Send test message**. The message should arrive on WhatsApp within seconds.

## Troubleshooting
- **"Server is missing ANTHROPIC_API_KEY"**: add the variable in Vercel and redeploy.
- **WhatsApp error mentioning the sandbox**: you haven't sent the join code from that number (or it expired).
- **Twilio "credentials" error**: re-copy Account SID and Auth Token (no spaces).
- **Build fails on Vercel**: open the failed deployment, read the log, and send it to Claude.
- **Blank page**: open the browser console (F12) and send the red error to Claude.

## Cost and safety
- There is no login yet, so anyone with your URL can use the AI chat on your API credit. Set a monthly spend limit in the Anthropic console, and only share the URL with people you trust until user accounts are built.
- Never paste API keys into code or GitHub. They belong only in Vercel's Environment Variables.
- The Twilio sandbox is for testing. Sending alerts to real customers needs a registered WhatsApp Business sender and pre-approved message templates for business-initiated messages.
