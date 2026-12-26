# 🏰 The Whispering Dungeon — Twilio Voice AI Hackathon

A real-time voice-controlled procedural dungeon crawler powered by **Twilio ConversationRelay**, **Gemini 2.5 Flash Tool Calling**, and a **Live WebSocket Audience Dashboard** (Track 2: The Voice-First NPC).

---

## 📅 Key Hackathon Dates & Rules
* **Personal Submission Target:** January 15, 2027
* **Official Deadline:** January 25, 2027 @ 5:00 PM PT (January 26, 2027 @ 6:30 AM IST)
* **Judging Period:** February 4 – February 16, 2027 *(Keep Twilio account funded & server live until Feb 16!)*
* **Winners Announced:** February 19, 2027 @ 2:00 PM PT via Devpost Email *(Reply within 10 business days to claim prize)*.
* **Mandatory Requirements:**
  * Built with **Twilio ConversationRelay** (Track 2: Voice-First NPC).
  * Everything in **English** (AI voice, YouTube video, description).
  * **Public GitHub repo** with **MIT License** visible at the top.
  * **Demo video under 3 minutes** on YouTube (show live call in first 10–15 seconds, no copyrighted music, no team story in video).
  * Provide working Twilio phone number (`+1 681 240 0359`) + Outbound "Call Me" trigger on web UI.

---

## ✅ Current Progress (Day 1 Completed — Dec 26, 2026)
1. **Twilio Account Upgraded:** $25 hackathon promo credits applied.
2. **Phone Number & Geo Permissions:** Purchased US Local number `+16812400359` (Voice enabled) and enabled India (`+91`) Geo Permissions for free outbound testing.
3. **Local Environment (`C:\dungeon-keeper`):**
   * Python 3.15.2 with `fastapi`, `uvicorn`, `websockets`, `twilio`, `google-genai`, `python-dotenv` installed.
   * `ngrok` installed and authenticated (`ngrok http 8000`).
   * `.env` file saved with `GEMINI_API_KEY`.
   * `main.py` saved with **5-Room Dungeon State**, **Malakor (Dungeon Keeper NPC)**, **Interruption Detection**, and **Gemini Tool Calling** (`move_room`, `take_key`, `persuade`, `update_mood`).
4. **First Live Test Call:** Successfully tested outbound call to `+919490833262` via Twilio.
5. **GitHub Repo:** Created public repo `the-whispering-dungeon` with MIT License & Python `.gitignore`.

---

## 🚀 Next Steps (Day 2 Onwards)
* **Step 1 (Live Audience Dashboard):** Build `index.html` and connect it via WebSockets to `main.py` so the browser shows the **5-Room Map**, **Player HP**, **Keeper Mood Meter**, **Live Transcript**, **Tool Call Logs**, and a **"Call Me to Play" (Outbound Call)** button.
* **Step 2 (Push Code to GitHub):** Upload `main.py`, `index.html`, and `requirements.txt` to this repo (ensuring `.env` stays ignored).
* **Step 3 (Cloud Hosting):** Deploy to **Render** or **Railway** so judges have 24/7 access until February 16, 2027.
* **Step 4 (Demo Video & Submit):** Record a <3-minute YouTube demo showing the live call + dashboard, and submit on Devpost by January 15, 2027.

---

## 🤖 Prompt to Paste in Any New Chat to Resume Immediately:
> "I am building 'The Whispering Dungeon' (Track 2: Voice-First NPC) for the Twilio Voice AI Hackathon. My backend is in `C:\dungeon-keeper\main.py` using Python FastAPI, Twilio ConversationRelay, and `google-genai` (`gemini-2.5-flash`) with 5 rooms, interruption handling, and tool calling (`move_room`, `take_key`, `persuade`, `update_mood`). My Twilio number is `+16812400359`. Now help me build Step 1 of my Next Steps: adding a Live WebSocket Audience Dashboard (`index.html`) with a 5-room visual map, live transcript, tool call logs, and a 'Call Me to Play' outbound call button."
