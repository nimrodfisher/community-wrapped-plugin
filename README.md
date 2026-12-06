<div align="center">

# 🎬 Community Wrapped

**Your community's year, Spotify-Wrapped style.**<br>
Claude turns your WhatsApp group chat into a 60-second vertical video. No editing skills needed.

![Claude skill](https://img.shields.io/badge/Claude-skill-D97757?style=for-the-badge)
![Privacy](https://img.shields.io/badge/no_names-percentages_only-22c55e?style=for-the-badge)
![Format](https://img.shields.io/badge/9%3A16-Reels_·_Stories_·_LinkedIn-8b5cf6?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-4a9eed?style=for-the-badge)

<img src="docs/preview.png" alt="Frames from a Community Wrapped video: intro, questions, busiest month, top topics, debate of the year, outro" width="100%">

<sub>Frames from a demo video made from a synthetic chat</sub>

</div>

---

## ⚡ Make yours in 3 steps

```mermaid
flowchart LR
    A["📲 <b>1. Export</b><br/>your WhatsApp group<br/>(without media)"] --> B["🧩 <b>2. Install</b><br/>the skill in Claude<br/>(once)"]
    B --> C["💬 <b>3. Ask</b><br/>'Make a Wrapped video<br/>for our community'"]
    C --> D["🎬 <b>Your video</b><br/>MP4, ready to post"]
    style A fill:#5B3DF5,color:#fff,stroke:none
    style B fill:#FF4FA3,color:#fff,stroke:none
    style C fill:#FF7A1A,color:#fff,stroke:none
    style D fill:#C6F432,color:#0B0B14,stroke:none
```

### 1️⃣ Export your chat

| 📱 iPhone | 🤖 Android |
|---|---|
| Open the group → tap the **group name** → **Export Chat** → **Without Media** | Open the group → **⋮** → **More** → **Export chat** → **Without media** |

You'll get a `.zip` (or `.txt`) file. Save it somewhere you can find it.

### 2️⃣ Install the skill (one time)

<table>
<tr><th>💻 Claude app (web / desktop)</th><th>⌨️ Claude Code</th></tr>
<tr valign="top"><td>

1. Download **[community-wrapped-video.zip](./dist/community-wrapped-video.zip)** (click **Download raw file**)
2. In Claude: **Customize → Skills → + → Create skill → Upload a skill**
3. Choose the zip. Done ✅

> Make sure **Settings → Capabilities → Code execution and file creation** is **on**.

</td><td>

```
/plugin marketplace add nimrodfisher/community-wrapped-plugin
/plugin install community-wrapped-video@community-wrapped
```

</td></tr>
</table>

### 3️⃣ Ask Claude

Open a new chat, attach the export, and paste:

```text
Make a Wrapped video for our community from this WhatsApp export.
We're "<community name>", the period is 2026, and we're based in <city / time zone>.
```

That's it. Claude works step by step and asks only what it needs right then:

```mermaid
flowchart TB
    S0["<b>Intake</b><br/>name · period · time zones"] --> S1["<b>Stats</b><br/>chat → percentages"]
    S1 --> S2["<b>Story</b><br/>you approve the captions"]
    S2 --> S3["<b>First draft</b> 🎬"]
    S3 --> S4["<b>Make it yours</b><br/>logo · photos · speakers · company logos · music"]
    S4 --> S5["<b>Final video</b> 🎉"]
    style S3 fill:#FF4FA3,color:#fff,stroke:none
    style S5 fill:#C6F432,color:#0B0B14,stroke:none
```

> 💡 **Tip:** you get a first draft from the chat alone. Logos, event photos and music are optional extras you can add afterwards.

---

## 🎞️ What's in the video

| Scene | Example |
|---|---|
| 👋 **Intro** | Your logo (or animated logo) + "WRAPPED 2026" |
| ❓ **Curious minds** | "22% of all messages were questions" |
| 📅 **Busiest month** | Bar chart, as a share of all messages |
| ⏰ **Peak hour** | "12:00: lunch-break talk" |
| 📆 **Busiest weekday** | "Weekend? What weekend?" |
| 🏆 **Top topics** | Your top 5, Spotify-artist style |
| 🔄 **Plot twist** | The month a new topic took the crown |
| ⚔️ **Debate of the year** | "Tool X: keep it or kill it?" |
| 🔥 **Busiest day** | What happened that day |
| 🤫 **The quiet ones** | "46% of voices spoke up exactly once" |
| 🙏 **Emoji of the year** | Your most-used emoji |
| 🎤 **Events** | Webinar count + speaker photos *(optional)* |
| 📸 **Meetups** | Photo montage *(optional)* |
| 🏢 **Where we work** | Company logo wall *(optional)* |
| 👋 **Outro** | Member count + "See you in 2027" |

Scenes without data are skipped automatically.

---

## 🔒 Privacy by design

| ✅ On screen | 🚫 Never on screen |
|---|---|
| Percentages | Message counts |
| Topics and time patterns | Member names or phone numbers |
| Community facts you provide (members, events) | Quotes or screenshots from the chat |
| Photos and speakers you choose | Per-person rankings |

- The stats script writes **no personal data**. A zip export is read in memory and never unpacked.
- Only image, video and font files can be copied into the project.
- 🎵 **Music:** use a file you supply. For Instagram, TikTok or YouTube, post the silent version and add the song from the app's licensed music library.

---

## 🛟 Troubleshooting

| Problem | Fix |
|---|---|
| Claude doesn't use the skill | Turn on **Code execution and file creation**, then say *"use the community-wrapped-video skill"* |
| Upload fails | Upload the **zip as downloaded**. It must contain the `community-wrapped-video/` folder |
| Peak hour looks wrong (e.g. 3 AM) | Tell Claude the time zone of the **phone that exported** the chat |
| Dates look swapped | Tell Claude your dates are day/month (`--date-order dmy`) |
| Only part of the year shows up | WhatsApp exports only what's on that phone. Export from a phone with the full history |

---

## 🗂️ What's inside

```
community-wrapped-plugin/
├── .claude-plugin/marketplace.json     # one-line install for Claude Code
├── dist/community-wrapped-video.zip    # upload-ready for the Claude app
├── docs/preview.png
└── skills/community-wrapped-video/
    ├── SKILL.md                        # short map: phases + rules
    ├── references/                     # one file per phase (read only when needed)
    ├── scripts/
    │   ├── wrapped_stats.py            # export → privacy-safe stats.json (pandas only)
    │   └── build_video.py              # stats + config → HyperFrames video project
    └── assets/                         # config + topic templates
```

Want to run it by hand? `python3 skills/community-wrapped-video/scripts/wrapped_stats.py` runs on a built-in demo chat.

---

<div align="center">

Built by **[Nimrod Fisher](https://github.com/nimrodfisher)** · Rendered with open-source **[HyperFrames](https://github.com/heygen-com/hyperframes)** · MIT License

⭐ If your community made one, share it and tag me!

</div>
