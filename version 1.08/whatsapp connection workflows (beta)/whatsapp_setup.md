# Spotter AI: WhatsApp Setup Guide (beta)

This guide connects Spotter AI to WhatsApp using the **official WhatsApp Cloud API from Meta**. There is no ban risk, and with Meta's test number it costs nothing.

Complete the main `setup.md` first (Supabase, credentials, sub-agents). This guide only replaces the Telegram channel with WhatsApp.

> Meta renames its menus often. If an item below has a slightly different name, look for the closest one.

## How it works

```
You on WhatsApp → Meta → n8n (Spotter AI) → Meta → You on WhatsApp
```

## Files used

From `version 1.08/whatsapp connection workflows (beta)/`:

| File | Purpose |
|---|---|
| `WhatsApp text.json` | Receives a message, calls Spotter AI, replies on WhatsApp |
| `whatsapp media.json` | Handles audio, images, PDFs and text files before they reach the agent |

Import both into n8n (**Workflows → Add workflow → Import from file…**).

> **Local installs:** Meta must be able to reach n8n, so you need the Ngrok tunnel from Step 1 of `setup.md`. Cloud installs need nothing extra.

---

## Part 1: Meta (developers.facebook.com)

### 1. Create the business portfolio

- Go to business.facebook.com and create a business portfolio with a simple name (e.g. "My Coaching"). Avoid words like Meta, WhatsApp, Facebook or Business.
- Make **one attempt at a time**. Too many attempts block the account for an hour.
- Turn on two-factor authentication when asked (use an authenticator app and save the recovery codes).

### 2. Create the app

- On developers.facebook.com click **Create app**, give it a name (e.g. "AI Coach Athletes") and choose the use case **Connect with customers on WhatsApp**.
- Link the business portfolio you just created.
- If asked for the integration type, choose **integrate with the API**, not "become a partner".
- If you create a **new app** later, the App ID, app secret and tokens all change. Always use the ones from the current app.

### 3. Test number and recipient

- Open the WhatsApp use case, then **Customize**, then **API setup** (steps 1, 2, 3).
- Here you find Meta's **test number**.
- In the **To / Recipient** field, add your personal number with country code (e.g. +39…) and confirm it with the code you receive on WhatsApp.
- Send the test message (the "order confirmation" template is fine) and **reply from your phone**. This opens the 24-hour window in which n8n can write to you freely.

### 4. Copy these values

- **Phone Number ID** (the ID of the test number)
- **WhatsApp Business Account ID** (called "messaging account ID" in some menus)
- **App ID** and **App secret**: in the app's **Settings → Basic** (reveal the secret with **Show** and your Facebook password)

> Do not confuse the Phone Number ID with the Business Account ID. They are two different numbers.

---

## Part 2: n8n

### 5. WhatsApp Trigger node (receives messages)

In `WhatsApp text`, open the node **Messaggio WhatsApp ricevuto**:

- Create the credentials with **Client ID = App ID** and **Client Secret = App secret** (from the correct app).
- Set **Trigger On** to **Messages**.
- **One WhatsApp Trigger per app only.** A second one causes the error "already has a webhook subscription".

### 6. The webhook (Meta → n8n)

- In Meta, open the **Webhook** section and enter:
  - **Callback URL:** the **Production URL** of the trigger node. It must contain `/webhook/`, **not** `/webhook-test/`.
  - **Verify token:** any value you like.
- The workflow must be **active** before you press **Verify and save**.
- Then **subscribe to the `messages` field**.

### 7. Subscribe the app to the WhatsApp account (decisive step)

> Without this, Meta's Test button works but real messages never arrive.

1. Open the **Graph API Explorer** (Tools menu on developers.facebook.com).
2. Select your app, add the permissions `whatsapp_business_management` and `whatsapp_business_messaging`, and click **Generate Access Token**.
3. Set the method to **POST**, enter `YOUR_BUSINESS_ACCOUNT_ID/subscribed_apps` as the address, leave the parameters empty and press **Submit**.
4. It must answer `{"success": true}`.
5. To check, use **GET** on the same address. Your app must appear in the result.

### 8. Reply node (WhatsApp Business Cloud, "Send message")

In `WhatsApp text`, open the node **Rispondi su WhatsApp**:

- **Sender Phone Number:** choose the test number from the drop-down (Fixed). If you enter the ID by hand, write it as text.
- **Recipient's Phone Number:** the number of the person who wrote, **as text**, with country code and **without** `+`:
  ```
  {{ String($('Messaggio WhatsApp ricevuto').item.json.messages[0].from) }}
  ```
  The node name inside the expression must match your trigger node. The error `replace is not a function` comes from the number being a number instead of text.
- The recipient must be on the **recipient list** in Meta and must have written within the last 24 hours.

### 9. Connect the agent and the media workflow

- In `WhatsApp text`, open the **Message an Agent** node and select **Spotter AI**.
- In the **Call 'whatsapp media'** node, re-select your imported `whatsapp media` workflow. Imported workflows get new IDs, so the original link will not work.
- In `whatsapp media`, add your **OpenAI** credential to the two nodes that use it (**Trascrivi audio** for audio transcription and **Descrivi immagine** for image description).

### 10. Permanent token

The token generated in the API setup page **expires after about 24 hours**. Create a permanent one:

1. In business.facebook.com open **Business settings → Users → System users** (not "test users").
2. Add a system user with the **Admin** role.
3. Assign your app and your WhatsApp account to it.
4. Generate a token with expiry **Never** and the two permissions `whatsapp_business_management` and `whatsapp_business_messaging`.
5. Paste it into **Access Token** in the credentials of the reply node in n8n and save.

### 11. Activate

Activate **both** workflows (`WhatsApp text` and `whatsapp media`).

---

## Final test

1. Both workflows are active.
2. Write to the test number from your phone.
3. Check **Executions** in n8n. A new execution must appear.
4. Spotter AI's reply arrives on WhatsApp.

## Errors already encountered

| Error | Cause |
|---|---|
| Only one webhook per app | Webhook entered by hand, or a second trigger. Fix: create a new app. |
| Cannot validate the URL | Workflow not active, or the test URL was used instead of the Production URL. |
| Meta test works, real messages do not arrive | The `subscribed_apps` call is missing (step 7). |
| Recipient not in allowed list | Number not added or not confirmed in Meta. |
| `replace is not a function` | Phone number written as a number instead of text (step 8). |
| Replies stop after about a day | The temporary token expired. Use a permanent system-user token (step 10). |

## Limits to remember

- The test number can only write to recipients you add by hand. This is fine for development. For real athletes you need a number of your own, **not** registered on the normal WhatsApp app.
- Within 24 hours of the athlete's last message you can reply freely. Outside that window you need approved, paid templates.
- Never share tokens or the app secret, not even in chat.
