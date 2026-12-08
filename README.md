# 🧑‍🍳 mystry-chef

<h1 align="center">🍳 THE KITCHEN IS OPEN. THE CHEF IS ARTIFICIAL. 💀</h1>

<p align="center">
  <b>Your fridge is full. Your brain is empty. Let AI cook.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Free%20AI-No%20Key%20Needed-22c55e?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Optional-Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/Built%20with-HTML%20%7C%20CSS%20%7C%20JS-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

---

## 🗿 The Lore

It's 2 AM.

You're standing in front of your refrigerator.

There's half an onion, three eggs, some suspicious vegetables, and absolutely ZERO cooking inspiration.

You stare at them.

They stare back.

**This is where mystry-chef enters the chat.** 🗣️

An AI-powered cooking companion that turns your available ingredients into recipe ideas — no account, no login, no API key.

Because ordering food for the 17th time this week is getting a little embarrassing. 💀

## 🚪 Zero Setup. Really.

Open the page and cook. That's it.

| What you need | Required? |
|---|---|
| Account / sign-up | ❌ Never |
| API key | ❌ Not needed |
| Payment | ❌ Never |
| Just a browser | ✅ Yes |

The site talks to a **free, keyless AI** out of the box, so any visitor on any device gets recipes immediately. If you happen to have a **Google Gemini** key, you can paste it in the 🔑 **API Key** button and generation runs on your own Gemini quota instead — but that step is optional, and nothing breaks without it.

## 🔥 What Can This Chef Do?

| Feature | The Reality |
|---|---|
| 🤖 AI Recipe Generation | Free keyless AI does the thinking. No login, no key. |
| 🥕 Ingredient Magic | Random ingredients? Not random anymore. |
| 🍽️ Recipe Suggestions | From fridge leftovers to actual meals. |
| ⚡ Simple Experience | No unnecessary tech circus. |
| 🎨 Clean Interface | At least something in your kitchen looks organized. |

## 🧪 The Technology Behind The Madness

- **HTML5** — The skeleton.
- **CSS3** — The drip.
- **JavaScript** — The brain cells.
- **Keyless AI (Pollinations)** — The actual chef, free and signup-free. 😭
- **Google Gemini API** — Optional upgrade, used only when a key is present.

No React. No 73 npm packages. No framework dependency crisis.

Just the OG trio doing their thing. 🤝

### 🔀 How the AI is picked

1. **Your own Gemini key** (from the 🔑 button, stored in `localStorage`) — used first if you pasted one.
2. **A built-in Gemini key** — only if the site owner set `DEFAULT_GEMINI_API_KEY` in `index.html` (it ships empty).
3. **Free keyless AI** — the default for everyone else.

If Gemini errors out or hits its quota, the free AI takes over automatically, so the page never dead-ends on a limits message.

## 👨‍🍳 How To Use?

1. Open mystry-chef. (No login, no key prompt.)
2. Enter the ingredients you have.
3. Hit **Unbox Recipes** and let the AI chef process your culinary chaos.
4. Get recipe inspiration.
5. Cook something. Hopefully edible. 💀

## ⚠️ A Message From The Kitchen

Out of the box this project needs **no key at all** — it runs on a free, keyless AI (Pollinations), so the public GitHub Pages site works for anyone, anywhere, with no sign-up.

A quick reality check on that free tier:
- It is **rate-limited, not infinite** — roughly 100 requests per day per IP, one request at a time, and about 45 seconds between requests.
- Limits are shared per IP, so a busy network can bump into them sooner. Past the limit the site shows "The free AI is catching its breath" instead of a recipe.
- Falls under Pollinations' own terms of use — fine for a hobby project, not for an SLA.

### 🔐 Bringing your own Gemini key (optional)

Want your own quota, better model, no per-IP sharing? Paste a Gemini key from [Google AI Studio](https://aistudio.google.com/apikey) into the 🔑 **API Key** button.

- Keys pasted there live **only in that visitor's `localStorage`** and are sent nowhere except Google's Gemini endpoint.
- To activate a key for *every* visitor, put it in `DEFAULT_GEMINI_API_KEY` in `index.html`.
- That's still **not secret** — this is a static site, so any visitor can read the key from the page source or DevTools. Use a restricted key on a separate Google Cloud project, and expect the quota to be shared by everyone who opens the site.
- For a genuinely private key, put a small serverless proxy in front of Gemini (Cloudflare Worker, Vercel function, etc.) that holds the key server-side and rate-limits per visitor. The front-end then calls your proxy URL instead of Google directly.

**Your recipes can be public. A real API key absolutely cannot.** 🔐

## 🧯 Troubleshooting

| Symptom | Fix |
|---|---|
| "The free AI is catching its breath" | The free tier is rate-limited (shared per IP). Wait a minute, then unbox again — or paste your own Gemini key. |
| "Failed to unbox recipes" | Check the connection and the browser console; the free AI endpoint may be briefly unreachable — retry. |
| Your saved recipes vanished | They live in `localStorage` of that browser/profile. Clearing site data wipes the Vault. |

## 📸 The Kitchen Experience

*Coming soon: Add a screenshot or GIF of mystry-chef here.*

## 📜 License

This project is licensed under the MIT License.

Do whatever the license allows. Just don't blame the chef if you burn the toast. 🔥

## 💬 One Last Thing...

If mystry-chef helped you discover what to cook instead of eating instant noodles AGAIN...

Drop a ⭐ on this repository.

It won't improve your cooking skills, but it will improve my day. 🗿

---

<p align="center">
  <b>MADE WITH ❤️, JAVASCRIPT & QUESTIONABLE CULINARY DECISIONS.</b>
  <br/>
  <br/>
  <i>"Why cook with your brain when you have artificial intelligence?"</i>
  <br/>
  <br/>
  🍳 <b>mystry-chef — Let him cook.</b> 🔥
</p>
