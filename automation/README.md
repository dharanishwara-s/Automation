# Daily Instagram Product Poster (n8n + Docker)

Automates posting 1 pending product per day at **10:00 AM IST (`Asia/Kolkata`)** from Google Sheets to Instagram using free-tier APIs.

## Files

- `docker-compose.yml` — Runs n8n in Docker with `Asia/Kolkata` timezone and persistent volume.
- `workflow.json` — Importable n8n workflow with container polling and error recording.
- `sample-products.csv` — 10-row sample product sheet (`id,name,category,description,price,status,postUrl,postedAt,error`).
- `.env.example` — Environment variable template (copy to `.env`; never commit `.env`).

---

## Quick Start

1. **Copy `.env.example` to `.env` and fill in your values:**
   ```bash
   cp .env.example .env
   ```
   Generate a random 32-character string for `N8N_ENCRYPTION_KEY`.

2. **Start n8n:**
   ```bash
   docker compose up -d
   ```
   Open `http://localhost:5678` and complete the initial n8n owner setup.

3. **Import the workflow:**
   - In n8n, click **Add workflow** → **Import from File** → select `workflow.json`.
   - Open **Read Products Sheet**, **Mark Row Posted**, and **Record Error in Sheet**, and select your **Google Sheets OAuth2** credential.
   - Toggle the workflow **Active**.

---

## Free-Tier Setup Steps

### 1. Google Sheets
1. Create a new Google Sheet and import `sample-products.csv` (`File` → `Import` → `Upload`).
2. Copy the Spreadsheet ID from the URL (`https://docs.google.com/spreadsheets/d/<GOOGLE_SHEET_ID>/edit`) into `GOOGLE_SHEET_ID`, and set `GOOGLE_SHEET_NAME` to the tab name (e.g. `Sheet1`).
3. In [Google Cloud Console](https://console.cloud.google.com/):
   - Create a project and enable the **Google Sheets API** (and **Google Drive API** if browsing sheets).
   - Configure the OAuth consent screen (External, add your Google account as a Test User).
   - Create an **OAuth 2.0 Client ID** (Web application) with redirect URI `http://localhost:5678/rest/oauth2-credential/callback`.
   - Add the Client ID and Client Secret in n8n under **Credentials** → **Google Sheets OAuth2 API** and sign in.

### 2. Gemini API (Free Tier)
1. Open [Google AI Studio](https://aistudio.google.com/apikey) and click **Create API Key**.
2. Paste the key into `GEMINI_API_KEY` in `.env`.

### 3. Cloudflare Workers AI (Free Tier)
1. Sign in to the [Cloudflare Dashboard](https://dash.cloudflare.com/) and copy your **Account ID** (found on the right sidebar of Workers & Pages) into `CLOUDFLARE_ACCOUNT_ID`.
2. Go to **My Profile** → **API Tokens** → **Create Token** → use the **Workers AI** template (or custom token with `Account | Workers AI | Read & Edit`).
3. Paste the token into `CLOUDFLARE_API_TOKEN` in `.env`.

### 4. Cloudinary (Free Tier)
1. Sign up for a free [Cloudinary](https://cloudinary.com/) account and copy your **Cloud Name** into `CLOUDINARY_CLOUD_NAME`.
2. Go to **Settings** → **Upload** → **Upload presets** → **Add upload preset**.
3. Set **Signing Mode** to **Unsigned**, save it, and copy the preset name into `CLOUDINARY_UPLOAD_PRESET`.

### 5. Meta Graph API (Instagram)
1. Switch your Instagram account to a **Business** or **Creator** account and link it to a **Facebook Page**.
2. Create an app in [Meta for Developers](https://developers.facebook.com/) (Business type) and add the **Instagram Graph API** product.
3. In **Graph API Explorer**, generate a User Access Token with permissions:
   - `instagram_basic`
   - `instagram_content_publish`
   - `pages_show_list`
   - `pages_read_engagement`
4. Exchange it for a **Long-Lived Token** (60 days, or a non-expiring Page/System User token in Business Manager) and set `META_ACCESS_TOKEN`.
5. Query `GET /me/accounts` → take the connected Page ID → query `GET /{page-id}?fields=instagram_business_account` to get your `META_IG_USER_ID`.

---

## Error Handling & Testing

- **Manual test:** Click **Test workflow** in n8n to run immediately against the first `pending` row without waiting for 10:00 AM IST.
- **On success:** The row's `status` becomes `posted`, with `postUrl` and `postedAt` (ISO timestamp in `Asia/Kolkata`) populated.
- **On failure:** Any error in Gemini, Cloudflare, Cloudinary, or Meta keeps `status` as `pending` and writes the error message to the `error` column so the next run can retry.
