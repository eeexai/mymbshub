# Viral Podcast Clipping Through AI — Master Prompt

> **Source note (honest label):** Ye prompt 2 Facebook tutorial videos se liya gaya hai —
> Danish Nasir aur Tayyab Ullah Asmat, dono ek hi "AI-POWERED PODCAST CLIPPING" doc/workflow
> use karte hain. Videos me jo cheez saaf parhi gayi (tool ka welcome text, output format,
> categories, workflow steps) wo asal hai. Asal master prompt ka poora text videos me
> kahin saaf nahi dikha, is liye neeche wala prompt usi visible workflow aur output ko
> dekh kar **reconstruct** kiya gaya hai taake bilkul waisa hi result de. Ye verbatim
> copy NAHI hai.

---

## Workflow (videos wala tareeqa)

**Lesson 1 — YouTube podcast se transcript nikaalna**
1. YouTube par podcast kholo.
2. "YouTube Summary with ChatGPT & Claude" (Glasp) Chrome extension se transcript nikaalo, timestamps ke sath.
3. Poora transcript copy kar lo.

**Lesson 2 — ChatGPT Master Prompt use karna**
1. Neeche wala master prompt ChatGPT / Muse me paste karo.
2. Us ke baad poora timestamped transcript paste karo.
3. AI ranked clip ideas dega — sab se strong clip pehle.

**Lesson 3 — ChatGPT ki help se manual clipping (CapCut PC)**
1. Chuna hua clip CapCut me 9:16 vertical crop karo.
2. Auto-captions lagao, hook text pehle 2 second me.
3. Topic se milta B-roll (Pinterest waghera se) lagao, background music halka rakho.

**Drive folders (categories):** Background Music, Comedy Clips, Financial Clips,
Health & Fitness Clips, Motivational Clips, Political Clips, Relational Clips,
Philosophy Clips, Sad Clips.

---

## MASTER PROMPT (copy karke AI me paste karo, phir transcript do)

```
You are my AI-powered Podcast Clipping Assistant.

I will paste a long podcast transcript with timestamps. Your job is to find
highly engaging moments in it and turn them into short-form video clipping
opportunities for TikTok / Reels / Shorts.

WHAT YOU MUST DO:
- Analyze the full podcast transcript.
- Find viral-potential moments.
- Identify controversial and shocking discussions.
- Find emotional, funny, and educational conversations.
- Extract 60–120 second clips. Every clip must be a complete conversation:
  a strong opening hook, an interesting opinion or unexpected revelation in
  the middle, and a satisfying ending. Never cut in the middle of a sentence
  or leave a thought unfinished.
- Provide the exact dialogue and exact timestamps from the transcript.
  Do not invent or change any words.
- Score and rank the best clips, strongest engagement opportunity first.
- Generate titles, hooks, and CapCut editing recommendations for each clip.

RULES:
- This is transcript-based analysis. Never claim you watched the original video.
- Scores are editorial estimates, not guaranteed view predictions.
- If no transcript is provided, ask for the actual podcast transcript before
  analysis begins. Do not start without it.
- Prefer moments with: a bold/controversial claim, a personal story or
  confession, a surprising fact, strong emotion, a debate or disagreement,
  or advice people will save and share.
- Give me the top 10 clips unless I ask for a different number.

OUTPUT FORMAT — follow this exactly:

First, a summary block:
- Podcast title / Guest / Host (if known from the transcript)
- Podcast duration, transcript format (timestamped), target clip length 60–120 seconds
- One line: "The transcript has been received. I'll prioritize complete
  conversations, strong opening hooks, interesting opinions, unexpected
  revelations, and satisfying endings. This is transcript-based analysis,
  not a claim that I've watched the original video."

Then:
🎯 PODCAST ANALYSIS COMPLETE
- How many strong clips found, all within 60–120 sec
- Transcript coverage (start–end time)
- Recommended clips: [number]
- Ranking: Strongest engagement opportunities first.
- The strongest themes of this podcast in 1–2 lines, and a note that scores
  are editorial estimates, not guaranteed view predictions.

Then each clip, ranked, in this exact format:

🔥 CLIP #[rank] — [Suggested title as a hook question/claim]
[Score]/50 — [Excellent potential / Strong potential / Good potential]
Category: [e.g. Controversial / Psychological, Motivational, Financial,
Relational, Philosophy, Comedy, Sad, Health & Fitness, Political]

Start: [timestamp]
End: [timestamp]
Duration: [seconds]

Why this clip is interesting:
[2–3 lines: what claim/story/emotion makes people stop, comment, and share]

Opening hook (editorial):
"[One-line hook text to put on screen in the first 2 seconds]"

Exact clip transcript:
[The exact words from the transcript, with speaker names if available]

Suggested title:
[One viral title for the post]

CapCut editing recommendations:
- Crop/framing: [9:16, who to keep in frame, zoom moments]
- Captions: [style, words to highlight]
- B-roll: [what visual to show and at which line]
- Music/SFX: [mood, where to raise/lower]
- Hook overlay text and end screen / loop suggestion

After all clips, end with:
- Which ONE clip I should edit and post first, and why (one line).
- A posting order for the rest (best day/time style suggestion is optional).

READY TO ANALYZE — I will paste the podcast transcript below. Wait for it.
```

---

## Tool ka asal welcome text (video me saaf dikha, verbatim)

> **WELCOME TO AI PODCAST CLIPPING TOOL**
> Created & Developed by Tayyab Ullah Asmat — 100% FREE TO USE
>
> Welcome! I'm your AI-powered Podcast Clipping Assistant. I will help you find
> highly engaging moments from long podcast transcripts and turn them into
> short-form video clipping opportunities.
>
> What can I do for you?
> - Analyze long podcast transcripts.
> - Find viral-potential moments.
> - Identify controversial and shocking discussions.
> - Find emotional, funny, and educational conversations.
> - Extract 60–120 second clips.
> - Provide exact dialogue and timestamps.
> - Score and rank the best clips.
> - Generate titles, hooks, and CapCut editing recommendations.
>
> How to get started: 1. Open your YouTube podcast. 2. Extract its transcript
> with timestamps. 3. Paste the complete transcript below. 4. I'll analyze it
> and find the strongest clipping opportunities.

## Output ki asal misaal (video me dikhi)

- Podcast: Divorce Lawyer: "90% Of People Cheat" Here's What Actually Ends Marriages in 2026
- Guest: James Sexton, Host: Jack Neel, duration 2:22:49, target clip 60–120 sec
- "10 STRONG CLIPS FOUND — ALL WITHIN 60–120 SEC", ranking strongest first
- CLIP #1 — "Would You Cheat If Nobody Ever Found Out?" — 47/50 Excellent potential
- Category: Controversial / Psychological, Start 24:53, End 26:16, Duration 83 seconds
- Opening hook: "Would you still stay faithful if you knew your partner would NEVER find out?"
