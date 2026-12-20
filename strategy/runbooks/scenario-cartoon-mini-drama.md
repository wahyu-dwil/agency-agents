# 🎬 Runbook: Cartoon Mini Drama Production (Content Factory)

> **Mode**: NEXUS-Micro per episode, NEXUS-Sprint per season | **Duration**: series setup 3-5 days, then 1-3 days per episode depending on the build phase | **Agents**: 10 Content Factory agents + 5 consultants

---

## Scenario

You're running an episodic cartoon mini drama: vertical 60 to 90 second episodes in Bahasa Indonesia with recurring characters, published to TikTok, Instagram Reels and YouTube Shorts. The line is the Content Factory: one Orchestrator routes nine specialists through a fixed episode state machine, all of them read and write one shared store, and a human approves at three gates (script, keyframe grid, final cut).

This runbook is the operating manual for that line: what to set up once, what happens at every status, which tool each step uses (ElevenLabs for voices, or [VoiceStudio](https://github.com/debpalash/VoiceStudio) to run them locally), what the human does at each gate, and how the build grows from Phase 1 to Phase 3. The line itself, the agents and the shot-table schema are described in [`examples/workflow-cartoon-mini-drama.md`](../../examples/workflow-cartoon-mini-drama.md) and in each `content-factory/` agent; this runbook does not repeat their templates.

**Principles the line keeps**
- **One agent, one job.** Each agent has fixed inputs, outputs and tools, so any one can be replaced.
- **Shared memory, not agent memory.** The series bible, asset registry and shot table live in the store; agents read from it every time.
- **Images first, video later.** Video is the most expensive step and only runs on keyframes that passed QC and Gate 2.
- **Humans own taste.** Agents do the volume; the human decides the story, the look and what is fit to publish.

## Agent Roster

### Content Factory (the line)
| Agent | Status it owns | Output |
|-------|----------------|--------|
| Content Factory Orchestrator | every transition | Dispatches, cost log, gate notifications |
| Content Factory Trend & Insight Analyst | `brief`, `review` | Episode brief; post-episode review and lessons in the bible |
| Content Factory Drama Scriptwriter | `script` | 60-90 s script with handoff notes |
| Content Factory Storyboard Artist | `storyboard` | Shot table (one row per 3-5 s shot) |
| Content Factory Character Art Director | `keyframes` | Keyframe per shot; character and location sheets at setup |
| Content Factory Visual QC Inspector | `keyframe_qc`, `clip_qc` | Score and written reason per keyframe and clip |
| Content Factory AI Animator | `animation` | 3-5 s clip per approved keyframe |
| Content Factory Voice Director | `voice` | Line renders, lip-sync, music and SFX cue sheet |
| Content Factory Episode Editor | `edit` | Final cut and Gate 3 review package |
| Content Factory Series Publisher | `publish` | Title, caption, hashtags, cover, schedule per platform |

### Consultants (called by the owner of a stage, never on the line by themselves)
| Agent | Called by | When |
|-------|-----------|------|
| TikTok Strategist | Series Publisher | Season setup and when TikTok numbers lag: sounds, hashtags, posting times |
| Instagram Curator | Series Publisher | Season setup: grid, pinned Reels, cover style, Stories teasers |
| Video Optimization Specialist | Series Publisher | Season setup: Shorts titles, playlists, related-video chaining |
| Short-Video Editing Coach | Episode Editor | Phase 1-2 when the cut is made by hand in CapCut; subtitle and pacing review |
| Legal Compliance Checker | Orchestrator | Season setup and before the first publish: voice consent, model licences, AI labels |

## Build Phases

Build in steps; start the next phase only when the previous one passes. The gates never go away; they only get faster.

| Phase | Agents running | Done by hand | Store | Pass criteria |
|-------|----------------|--------------|-------|---------------|
| **1. Assistant** | Scriptwriter, Storyboard Artist, Character Art Director (+ QC by eye) | Animation, voice (ElevenLabs), edit (CapCut), publishing | Folder of Markdown/CSV files or Google Sheets | 3-5 episodes published with consistent characters |
| **2. Semi-automatic** | + Orchestrator, Visual QC Inspector, AI Animator, Voice Director | Gates only, plus the edit if the Editor is not scripted yet | Google Sheets/Airtable or Supabase | One episode runs from brief to final cut with the human touching nothing but the three gates |
| **3. Factory** | + Episode Editor (FFmpeg build), Series Publisher, Trend & Insight review loop | Gates | Supabase (Postgres + storage) | Several episodes in parallel; a second series with its own bible |

### Phase 1 store layout (files)

```text
series/<series-slug>/
├── bible.md                 # premise, tone, relationships, visual rules, lessons
├── characters/<name>.md     # traits, speech, visual_dna, voice_id, sheet file names
├── characters/<name>_sheet.png, <name>_expressions.png
├── locations/<slug>.md      # description, angles, sheet file names
└── episodes/<S01E01>/
    ├── brief.md
    ├── script.md
    ├── shots.csv            # the shot table; one writer per column (see Orchestrator)
    ├── keyframes/shot01.png ...
    ├── clips/shot01.mp4 ...
    ├── audio/               # one file per line + dialogue.wav + music.wav
    ├── approvals.md         # gate, decision, notes, date
    └── final/<S01E01>_final.mp4
```

The `shots.csv` columns follow the `shots` table in the Orchestrator, so moving to Sheets or Supabase in Phase 2-3 is a copy, not a redesign.

## Series Setup (once per series, 3-5 days)

```
Day 1: Bible
├── Human + Drama Scriptwriter → series bible
│   ├── Premise, genre, tone, audience, format (9:16, everyday Bahasa Indonesia)
│   ├── Family and relationships, character traits, speech style, catchphrases
│   └── Season arc and first 10 episode conflicts
└── Trend & Insight Analyst → hook bank seeded from comparable series

Day 2-3: Assets
├── Character Art Director → per character: turnaround, expression sheet, outfit board,
│   visual_dna (English, pasted verbatim into every prompt); series style block
├── Character Art Director → location sheets (3 angles each) for the fixed locations
├── Character Art Director → lineup image of the cast side by side (height reference)
└── Visual QC Inspector → test 5 poses per character; fix visual_dna where it drifts

Day 3-4: Voices
├── Voice Director → casting card per character (age read, texture, rate, signature, test line)
├── Design and save each voice in ElevenLabs (or VoiceStudio), store voice_id
└── Legal Compliance Checker → consent for any cloned voice; licence of every model used

Day 5: Packaging + sign-off
├── Series Publisher (+ TikTok Strategist, Instagram Curator, Video Optimization
│   Specialist) → packaging kit: cover style, caption formula, hashtag set, playlist names,
│   posting times
└── Human approves the bible, sheets, voices and kit. Nothing episodic starts before this.
```

## The Episode Line

Each row is one status in the Orchestrator's state machine. The Orchestrator advances only when the stage's output is complete and, at a gate, a human decision is recorded.

| # | Status | Owner | Reads from store | Writes to store | Tool |
|---|--------|-------|------------------|-----------------|------|
| 1 | `brief` | Trend & Insight Analyst | bible lessons, last episode metrics, comments | `brief.md` | Platform analytics, vidIQ, web search |
| 2 | `script` | Drama Scriptwriter | brief, bible, previous episode summaries | `script.md` | Claude |
| — | **GATE 1: script** | Human | `script.md` | `approvals.md` | — |
| 3 | `storyboard` | Storyboard Artist | approved script, characters, locations | `shots.csv` | Claude |
| 4 | `keyframes` | Character Art Director | shots, visual_dna, sheets, style block | `image_prompt`, `keyframes/` | GPT Image, Nano Banana, Seedream, or Flux + LoRA |
| 5 | `keyframe_qc` | Visual QC Inspector | keyframes, sheets | `qc_score`, `qc_notes` | Vision model (Claude, Gemini) |
| — | **GATE 2: keyframe grid** | Human | contact sheet of all keyframes | `approvals.md` | — |
| 6 | `animation` | AI Animator | approved keyframes, action per shot | `video_prompt`, `clips/` | Seedance 2, Kling, Veo 3.1, or WAN 2.2 |
| 6 | `voice` (parallel) | Voice Director | dialogue, speaker, voice_id per character | `audio/`, cue sheet | **ElevenLabs**, or VoiceStudio (local) |
| 7 | `clip_qc` | Visual QC Inspector | clips, sheets | `qc_score`, `qc_notes` | Vision model |
| 8 | `edit` | Episode Editor | clips, audio, cue sheet, shot order | `final/`, review package | CapCut/Kapwing (Phase 1-2), FFmpeg (Phase 3) |
| — | **GATE 3: final cut** | Human | final cut, review package | `approvals.md` | — |
| 9 | `publish` | Series Publisher | final cut, script, packaging kit | package per platform, schedule | Platform apps, API or scheduler |
| 10 | `review` (48-72 h) | Trend & Insight Analyst | platform metrics, comments | review, lessons into the bible | Platform analytics |

### What the human does at each gate

| Gate | Look at | Decide | Typical time |
|------|---------|--------|--------------|
| 1. Script | The script read aloud once at speaking pace | APPROVE, or notes per scene | 5 min |
| 2. Keyframes | One grid of every keyframe, escalated shots flagged | APPROVE ALL, REDO shot numbers with notes, or HOLD | 5 min |
| 3. Final cut | The episode once, full screen, on a phone | APPROVE, or notes with timestamps | 3 min |

Gate 1 is the cheapest and most important: a weak story is not saved by visuals.

### Retry rules

- A keyframe that fails QC is retried with a prompt corrected from the QC reason, never the same prompt. Maximum 3 attempts, then it goes to the human at Gate 2.
- A broken clip (morphing, glitch) is retried at most 2 times; after that it goes back to its keyframe, or the Storyboard Artist splits the shot in two.
- The Orchestrator stops the episode when the next call would exceed the budget, and asks the human.
- Every rejection is stored with its reason. A repeated pattern (one character failing in profile) means the sheet or `visual_dna` needs fixing, not more retries.

## Voice Step

**Default: ElevenLabs.** Design one voice per character with Voice Design from its casting card (or clone a consenting voice actor), save it under the character's name and store its voice ID as `voice_id`. Generate one file per dialogue line with that voice, language Indonesian, two or three takes per line; on the expressive model (Eleven v3), square-bracket audio tags such as `[excited]` or `[whispers]` direct the delivery. Name files `shotNN_<speaker>` from the shot table and write `audio_url` per shot.

**Local alternative: VoiceStudio.** VoiceStudio runs text-to-speech, voice design and voice cloning on your own machine (no API key, no per-character cost). Use it when you want voices to stay offline or to cut voice cost at volume:

**Setup (once per series)**
1. Install VoiceStudio and download an engine in the Model Manager that speaks Indonesian well.
2. **Check the licence of that engine before monetizing.** The default engine's weights (OmniVoice) are non-commercial (CC-BY-NC); a monetized channel is commercial use. Pick an engine whose licence the Model Manager shows as allowing commercial output.
3. Create one voice per character, either with **Voice design** (describe age, texture and pace from the casting card, then keep the seed fixed) or **Voice cloning** from a consenting voice actor. Save each as a voice profile named exactly like the character; that name is the character's `voice_id`.
4. Add character names and slang to the pronunciation lexicon.

**Per episode**
1. The Voice Director turns the line render sheet into a **Stories** script, one dialogue line per row:
   ```text
   [voice:Betty] [emotion:panicked, rising pitch] Ya ampun, Mas... itu kan batik Ayah!
   [pause 0.5s]
   [voice:Burhan] [emotion:slow, stern] Dengar, Mas. Itu seragam dinas Ayah.
   ```
2. `[emotion:]` works only on engines that support per-line emotion (IndexTTS2, CosyVoice 3, VoxCPM2 at the time of writing) and resets at each `[voice:]`. On any other engine, remove the emotion tags: an engine that does not know a tag may read it aloud.
3. Render one file per line, so the editor can cut audio to picture; name files `shotNN_<speaker>.wav` from the shot table.
4. Lip-sync per the Voice Director's options: a separate lip-sync pass for on-camera lines (strongest voice consistency across episodes), no lip-sync for wide shots, backs and reactions. Avoid video-model native audio for main characters; it changes their voice from shot to shot.
5. Write `audio_url` per shot and the music and SFX cue sheet to the store.

## Publishing to the Three Platforms

The Series Publisher owns the package; the platform agents set the rules once in the packaging kit and are called again only when a platform lags.

| | TikTok | Instagram Reels | YouTube Shorts |
|---|---|---|---|
| Consultant | TikTok Strategist | Instagram Curator | Video Optimization Specialist |
| Length | Limit is set per account (check TikTok Studio); 60-90 s is fine | Only Reels of 3 min or less are recommended to non-followers | Up to 3 min, vertical |
| Series navigation | Profile playlist, "Part N" on cover | Pinned Reels, Stories teaser for the next part | Season playlist, related-video link to the next part |
| Caption | Question first, 3-6 hashtags | Question first, 3-6 hashtags | Title carries the hook and part number, 1-3 hashtags |
| Stagger | 19:00 WIB | +15 min | +30 min |

Posting times are a starting point; the Trend & Insight Analyst replaces them with the series' own data after a few episodes.

**AI labels:** YouTube, TikTok and Instagram require disclosure of *realistic* AI content; a clearly cartoon episode generally does not need it, and turning the label on does not reduce reach. The Legal Compliance Checker confirms the current rules once per season, and the package records the decision in `ai_label`.

## Metrics

| Metric | Read at `review` | Owner of the fix |
|--------|------------------|------------------|
| 3-second hold | per platform | Trend & Insight Analyst (hook bank) → Scriptwriter |
| Average watch time and completion | per platform | Storyboard Artist, Episode Editor |
| Biggest retention drop, mapped to shot number | per episode | Storyboard Artist |
| Shares and comments per 1,000 views | per platform | Scriptwriter (turn, cliffhanger) |
| QC attempts per character | per episode | Character Art Director (sheet, `visual_dna`) |
| Cost per episode vs budget | per episode | Orchestrator |
| Human minutes per episode | per episode | Orchestrator (target: three short gates) |

## Activation Prompts

```text
Activate the Content Factory Orchestrator. Series: "<series>". Store: series/<series-slug>/.
Start episode S01E01 with a budget of <amount>. Stop at every gate and show me what to review.
```

```text
Activate the Content Factory Voice Director. Read episodes/S01E01/shots.csv and the casting
cards in characters/. Write the line render sheet for ElevenLabs: one row per line with the
file name, the character's voice and the text with Eleven v3 audio tags for delivery.
```

```text
Activate the Content Factory Series Publisher. Read episodes/S01E01/script.md and the packaging
kit in bible.md. Write the TikTok, Reels and Shorts package and a staggered schedule.
```

## Worked Example

A pilot episode of *Keluarga Jagoan* taken through every status of this runbook:
[`examples/workflow-cartoon-mini-drama-pilot.md`](../../examples/workflow-cartoon-mini-drama-pilot.md).
