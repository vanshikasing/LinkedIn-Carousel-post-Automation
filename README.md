# 🎠 LinkedIn Carousel Post Automation — n8n + Gemini AI

An AI-powered automation workflow built with **n8n** that generates a complete **10-slide LinkedIn Carousel post** — including AI-written prompts, AI-generated images, and auto-publishes directly to your LinkedIn profile — all from a single form submission.

---

## ✨ What This Workflow Does

```
You fill a simple form (Topic + Audience + Description)
              ↓
Google Gemini AI generates 10 professional carousel slide prompts
              ↓
Gemini Image AI generates a stunning image for each slide
              ↓
All 10 images are uploaded to LinkedIn automatically
              ↓
A complete Carousel Post is published on your LinkedIn profile
```

**No manual designing. No manual posting. Just fill the form and watch it go live.**

---

## 🗂 Workflow Nodes Overview

| # | Node | Tool | What it does |
|---|---|---|---|
| 1 | On form submission | n8n Form Trigger | Collects Topic, Target Audience, Description |
| 2 | Message a model | Google Gemini Flash | Generates 10 detailed image prompts for all slides |
| 3 | Code in JavaScript | n8n Code | Parses and splits Gemini response into 10 individual prompts |
| 4 | Loop Over Items | n8n Loop | Processes each slide prompt one by one |
| 5 | Generate an image | Gemini 2.5 Flash Image | Generates a professional image for each slide |
| 6 | Register Upload | LinkedIn API | Registers each image upload with LinkedIn servers |
| 7 | Code in JavaScript1 | n8n Code | Merges image binary data with upload registration data |
| 8 | Upload to LinkedIn | LinkedIn API | Uploads each image to LinkedIn media server |
| 9 | Aggregate | n8n Aggregate | Collects all 10 uploaded image asset URNs |
| 10 | Code in JavaScript2 | n8n Code | Builds the final carousel post JSON structure |
| 11 | Create Post | LinkedIn ugcPosts API | Publishes the completed carousel to your LinkedIn |

---

## 🎨 Carousel Slide Structure (Auto-Generated)

| Slide | Content Type |
|---|---|
| Slide 1 | 🔥 Powerful Hook |
| Slide 2 | 😓 Problem / Struggle |
| Slides 3–8 | 💡 Educational Value Points / Tips / Solutions |
| Slide 9 | 📋 Summary / Key Takeaways |
| Slide 10 | 💪 Strong CTA / Closing Line |

---

## ✅ Prerequisites

| Requirement | Details |
|---|---|
| n8n | Local install or [n8n Cloud](https://n8n.io) |
| Google Gemini API | For text + image generation |
| LinkedIn Developer App | For OAuth2 access to post on LinkedIn |
| LinkedIn Account | The profile where posts will be published |

---

## 🔧 Step-by-Step Setup

### Step 1 — Import the Workflow

1. Download `Vanshika Carousel linkedin post n8n.json` from this repository
2. Open n8n → click **"+ New Workflow"**
3. Click the **three-dot menu (⋮)** → **"Import from file"**
4. Select the downloaded `Vanshika Carousel linkedin post n8n.json`
5. All nodes load automatically — now set up credentials below

---

### Step 2 — Set Up Google Gemini API

Used by **2 nodes**: `Message a model1` (text) and `Generate an image1` (image)

**Steps:**
1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Click **"Create API Key"** → copy it
3. In n8n → **Settings → Credentials → Add Credential**
4. Search: **"Google Gemini (PaLM) API"**
5. Paste your API key → Save

> 💡 You can use the same API key for both the text and image Gemini nodes, or create two separate credentials.

**Connect to nodes:**
- Open `Message a model1` → Credential → select your Gemini credential
- Open `Generate an image1` → Credential → select your Gemini credential

---

### Step 3 — Set Up LinkedIn OAuth2

Used by: `Register Upload`, `Upload to LinkedIn`, `Create Post`

**Steps to create a LinkedIn Developer App:**

1. Go to [linkedin.com/developers/apps](https://www.linkedin.com/developers/apps)
2. Click **"Create app"**
3. Fill in:
   - App name: `n8n Carousel Bot` (or any name)
   - LinkedIn page: your company/personal page
   - App logo: any image
4. Click **Create app**
5. Go to the **"Auth"** tab and copy:
   - **Client ID**
   - **Client Secret**
6. Under **"OAuth 2.0 settings"** → Authorized redirect URLs → Add:
   ```
   http://localhost:5678/rest/oauth2-credential/callback
   ```
   *(Replace localhost:5678 with your n8n URL if using cloud)*

7. Go to the **"Products"** tab → Request access to:
   - ✅ **Share on LinkedIn**
   - ✅ **Sign In with LinkedIn using OpenID Connect**

**Connect in n8n:**
1. Settings → Credentials → Add Credential → **"LinkedIn OAuth2 API"**
2. Enter Client ID and Client Secret
3. Click **"Connect my account"** → sign in with LinkedIn → grant permissions

---

### Step 4 — Update Your LinkedIn Person URN

> ⚠️ This is **critical** — without this step, posts will go to the wrong account.

The workflow has a hardcoded LinkedIn Person URN. You must replace it with your own.

**How to find your LinkedIn URN:**

**Option A — Use the HTTP Request node already in the workflow:**
1. Open the `HTTP Request` node in n8n
2. Connect your LinkedIn OAuth2 credential
3. Click **Execute step**
4. The output will contain your `sub` field — that is your LinkedIn ID
5. Your URN = `urn:li:person:YOUR_ID`

**Option B — From LinkedIn URL:**
1. Go to your LinkedIn profile
2. Your profile URL: `linkedin.com/in/your-username`
3. Use the LinkedIn API or developer tools to get your numeric/string ID

**Where to update the URN in the workflow:**

**In `Register Upload` node** → JSON Body:
```json
"owner": "urn:li:person:YOUR_LINKEDIN_ID"
```

**In `Code in JavaScript2` node** → JavaScript code:
```javascript
author: "urn:li:person:YOUR_LINKEDIN_ID"
```

Replace `YOUR_LINKEDIN_ID` with your actual LinkedIn person ID in both places.

---

### Step 5 — Customize the Post Caption

In the `Code in JavaScript2` node, find this line:
```javascript
shareCommentary: { text: "Your carousel caption here" }
```
Replace `"Your carousel caption here"` with your default caption, or make it dynamic using form inputs.

---

### Step 6 — Test the Workflow

1. Click **"Execute workflow"** in n8n
2. A form will open in your browser automatically
3. Fill in the fields and submit
4. Watch all nodes turn green ✅
5. Check your LinkedIn profile — your carousel should be live within 1–2 minutes

---

## 📋 Form Fields

When you run the workflow, fill in these fields:

| Field | What to enter | Example |
|---|---|---|
| **Target** | The main topic of your carousel | `Personal Branding for Developers` |
| **Target Audience** | Who this post is for | `Software engineers, tech founders` |
| **Description** | Any extra context or angle | `Focus on LinkedIn growth tips` |

---

## 🔑 Credentials Summary

| Credential | Used in Nodes | Where to Get |
|---|---|---|
| Google Gemini (PaLM) API | Message a model1, Generate an image1 | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| LinkedIn OAuth2 API | Register Upload, Upload to LinkedIn, Create Post | [linkedin.com/developers/apps](https://www.linkedin.com/developers/apps) |

---

## ✅ Final Checklist Before Going Live

| Step | Action |
|---|---|
| ☐ Import workflow | Import `workflow.json` into n8n |
| ☐ Gemini API key | Connect to both Gemini nodes |
| ☐ LinkedIn OAuth2 | Connect to Register Upload, Upload to LinkedIn, Create Post |
| ☐ Update LinkedIn URN | Replace `rRWE-qOBiO` with your own LinkedIn person ID in 2 places |
| ☐ Update post caption | Edit the caption text in `Code in JavaScript2` |
| ☐ Test run | Execute workflow → fill form → verify post appears on LinkedIn |
| ☐ Activate | Click Publish in n8n for fully automated operation |

---

## 🛠 Tech Stack

| Tool | Purpose |
|---|---|
| [n8n](https://n8n.io) | Workflow automation engine |
| [Google Gemini Flash](https://ai.google.dev) | AI text generation (slide prompts) |
| [Google Gemini 2.5 Flash Image](https://ai.google.dev) | AI image generation (slide visuals) |
| [LinkedIn API v2](https://learn.microsoft.com/en-us/linkedin/) | Carousel image upload + post creation |

---

## 🔐 Security Notes

> **Never commit these to GitHub:**
> - Google Gemini API key
> - LinkedIn Client ID / Client Secret
> - LinkedIn OAuth tokens

The `workflow.json` file does **not** contain your actual credentials — only references. Each person who imports must connect their own credentials in n8n.

---

## 💡 Tips for Best Results

- **Be specific with your topic** — instead of "AI", use "How to use AI tools to save 3 hours daily"
- **Define your target audience clearly** — this shapes the tone and content of the slides
- **The carousel is ready to post** — Gemini generates professional, branded slide visuals automatically
- **Carousel posts get 3x more impressions** on LinkedIn compared to regular image posts

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

