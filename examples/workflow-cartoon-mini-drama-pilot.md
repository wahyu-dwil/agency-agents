# Workflow Example: Keluarga Jagoan Pilot (S01E01)

> One episode taken through every status of [`strategy/runbooks/scenario-cartoon-mini-drama.md`](../strategy/runbooks/scenario-cartoon-mini-drama.md), run as **Phase 1 (Assistant)**: the Scriptwriter, Storyboard Artist and Character Art Director are agents; animation, voice, edit and publishing are done by hand with their outputs.

The series is in Bahasa Indonesia, so the brief, script, lines and captions are in Indonesian. Prompts and `visual_dna` stay in English because they are pasted into image and video models.

**Source of truth:** the approved series bible *Keluarga Jagoan* (characters, speech, `visual_dna`, style block, locations). Everything marked **⚠️ Assumption** below is a guess for this pilot that the bible does not settle; confirm or replace it at the gate where it matters.

## Series Setup Status

| Item | Status |
|------|--------|
| Bible: premise, relationships, traits, speech, decisions | ✅ Approved |
| Character sheets (turnaround + expressions) for Betty, Burhan, Junior | ✅ Done |
| `visual_dna` per character, series style block | ✅ In the bible |
| Lineup image (heights: Burhan 165 cm, Betty 160 cm, Junior 165 cm) | ⬜ To do |
| Location sheets: ruang tamu, dapur, kamar Junior, teras | ⬜ To do (this pilot needs ruang tamu only) |
| Voice casting cards and ElevenLabs voices | ⬜ Drafted below |
| Packaging kit | ⬜ Drafted below |

---

## 1. `brief` — Trend & Insight Analyst

```markdown
# Brief S01E01

**Conflict (one sentence)**: Junior goes live on TikTok in the living room selling Ayah's batik
collection as "batik vintage", and Burhan walks in from work mid-sale.
**Featured characters**: Junior (lead), Burhan (antagonist), Betty (makes it worse)
**Location**: Ruang tamu (existing location, needs its sheet)
**Hook (first 3 seconds)**: Junior to his phone on a ring light, holding up a batik shirt:
"Batik vintage, Kak! Cuma seratus ribu!" Burhan is standing in the doorway behind him.
**Turn**: Burhan sees the sales total and, instead of scolding, says the parang motif is priced too low.
**Cliffhanger**: One of the shirts already sold is Burhan's uniform for tomorrow's ceremony.
**Why now**: Pilot. Sets up the core clash of the series (old way vs Gen Z hustle) in one room,
and plants Burhan's secret pride in Junior. ⚠️ Assumption: live-selling is a familiar, relatable trigger for the audience.
**Callbacks**: None (pilot). Plant: the ring light and phone tripod become Junior's recurring "business setup".
**Avoid**: Do not resolve the uniform problem; that is S01E02.
```

## 2. `script` — Drama Scriptwriter

```text
S01E01 "Batik Vintage"   Target: 68 s   Words: ~110

[SCENE 1] RUMAH KELUARGA JAGOAN, RUANG TAMU, SORE
A phone on a tripod with a ring light. A clothes rack of batik shirts. Junior is live.

JUNIOR
(to the phone, holding up a brown batik shirt)
Batik vintage, Kak! Motif parang, cuma seratus ribu!

(Behind him, Burhan stands in the doorway with his work bag. Frozen.)

BETTY
(from the kitchen doorway, a vegetable basket on her arm)
Ya ampun, Mas... itu kan batik Ayah!

BURHAN
(adjusts his glasses)
Dengar, Mas. Itu seragam dinas Ayah.

JUNIOR
(thumbs up)
Tenang aja, Yah! Udah laku tiga!

BURHAN
Tiga?!

(Insert: the live comments. "Bu Ida Pengajian: saya ambil satu ya Kak 😍")

BETTY
(grabs the phone)
Bu Ida pengajian yang beli? Nanti dikira kita bangkrut, Yah!

JUNIOR
Bukan bangkrut, Bu. Ini namanya cuan.

(Burhan takes the phone. Reads the total. A long beat.)

BURHAN
Enam ratus ribu...
(adjusts his glasses again)
Yang motif parang kemurahan, Mas. Naikkan jadi dua ratus.

(Betty and Junior stare at him.)

JUNIOR
Ayah... mau jadi partner bisnis?

BURHAN
(straightens up)
Ayah cuma tidak mau batik bagus dijual murah.

[CLIFFHANGER]
JUNIOR
(scratching his comb, sheepish)
Yah... yang laku tadi... termasuk batik buat upacara besok.

(Burhan freezes. One sweat drop. Betty covers her bill.)

BURHAN
Junioooor.

(Hard cut to black. BERSAMBUNG.)
```

```text
CAST: Junior, Burhan, Betty
LOCATIONS: rumah-keluarga-jagoan/ruang-tamu
PROPS: phone on tripod with ring light (NEW, recurring), clothes rack with 5 batik shirts,
       Burhan's work bag, Betty's vegetable basket
CONTINUITY: default outfits from the bible; Burhan has just come home from work
CALLBACK: none (pilot)
```

**Bible check:** Betty calls Junior "Mas" and opens with "Ya ampun, Mas..." ✔ · Burhan says "Dengar, Mas...", adjusts his glasses before lecturing, says the full name stretched when angry, is thrifty and secretly proud ✔ · Junior says "Tenang aja, Yah!" with a thumbs up, calls his parents Ayah and Ibu, has a business idea ✔ · ends on a cliffhanger, not a moral ✔ · Betty cares about face in front of the pengajian friends ✔

### GATE 1: script

```text
[GATE 1] S01E01 "Batik Vintage" is waiting for script review
Runtime estimate: 68 s, ~110 words
Reply: APPROVE | NOTES <scene/line + note>
```

## 3. `storyboard` — Storyboard Artist

```text
SCENE 1  rumah-keluarga-jagoan/ruang-tamu  Late afternoon, warm window light from screen right
Screen sides: Junior CENTER-LEFT (facing his phone, camera right), Burhan RIGHT (front door),
Betty LEFT (kitchen doorway)
Allowed angles: sofa-front, doorway, reverse-from-sofa
```

```csv
shot_no,duration_s,characters,location,angle,framing,action,speaker,dialogue,continuity
1,4,Junior,ruang-tamu,sofa-front,medium close-up,"Junior holds a brown batik shirt up to his phone on a tripod, ring light on, grinning",Junior,"Batik vintage, Kak! Motif parang, cuma seratus ribu!","Ring light screen right of Junior"
2,3,Burhan,ruang-tamu,doorway,medium,"Burhan in the front doorway with his work bag, frozen, mouth slightly open",,,"Work bag in right wing-hand"
3,4,Betty,ruang-tamu,reverse-from-sofa,medium,"Betty in the kitchen doorway, basket of vegetables on her arm, wing-hand to her cheek",Betty,"Ya ampun, Mas... itu kan batik Ayah!",
4,4,Burhan,ruang-tamu,doorway,medium close-up,"Burhan adjusts his glasses with one wing-hand, stern",Burhan,"Dengar, Mas. Itu seragam dinas Ayah.",
5,3,Junior,ruang-tamu,sofa-front,medium close-up,"Junior turns to camera with a big thumbs up",Junior,"Tenang aja, Yah! Udah laku tiga!",
6,2,Burhan,ruang-tamu,doorway,close-up,"Burhan's eyes go wide behind his glasses",Burhan,"Tiga?!",
7,3,,ruang-tamu,insert,insert,"Phone screen: live comments scrolling, a heart burst",,,"Comment text added in edit, not generated"
8,4,"Betty;Junior",ruang-tamu,sofa-front,medium two-shot,"Betty snatches the phone from the tripod, horrified; Junior reaches for it",Betty,"Bu Ida pengajian yang beli? Nanti dikira kita bangkrut, Yah!",
9,3,Junior,ruang-tamu,sofa-front,medium close-up,"Junior shrugs, confident",Junior,"Bukan bangkrut, Bu. Ini namanya cuan.",
10,4,Burhan,ruang-tamu,reverse-from-sofa,medium close-up,"Burhan holds the phone, reading the total, glasses reflecting the screen",Burhan,"Enam ratus ribu...","Phone now in Burhan's hand"
11,5,Burhan,ruang-tamu,reverse-from-sofa,close-up,"Burhan adjusts his glasses, a small smile he tries to hide",Burhan,"Yang motif parang kemurahan, Mas. Naikkan jadi dua ratus.",
12,3,"Betty;Junior",ruang-tamu,sofa-front,medium two-shot,"Betty and Junior stare at Burhan, beaks open",Junior,"Ayah... mau jadi partner bisnis?",
13,4,Burhan,ruang-tamu,reverse-from-sofa,medium,"Burhan straightens up, dignified, hands the phone back",Burhan,"Ayah cuma tidak mau batik bagus dijual murah.",
14,5,Junior,ruang-tamu,sofa-front,medium close-up,"Junior scratches his comb, sheepish smile",Junior,"Yah... yang laku tadi... termasuk batik buat upacara besok.",
15,4,"Burhan;Betty",ruang-tamu,reverse-from-sofa,medium two-shot,"Burhan frozen with one cartoon sweat drop; Betty covers her bill with both wing-hands",,,
16,3,Burhan,ruang-tamu,reverse-from-sofa,close-up,"Burhan, eyes closed, takes a slow breath",Burhan,"Junioooor.","Hard cut to black after the line"
```

Total 58 s of picture before trims and the end card; the editor pads silent beats only where the cue sheet needs them (no silence over 3 s).

## 4-5. `keyframes` + `keyframe_qc` — Character Art Director, Visual QC Inspector

Every keyframe prompt is the bible's style block + shot framing + each character's `visual_dna` verbatim + action + setting + keep/avoid, with the character sheet panels (cropped, no labels) and the ruang tamu sheet attached.

**Shot 4 (Burhan)**
```text
STYLE: stylized 3D animated film look, soft rounded shapes, expressive eyes, soft global illumination, gentle rim light, warm muted palette of dusty rose, sage green, cream, mustard, brown and navy.
SHOT: medium close-up, eye level, character centered slightly right, vertical 9:16.
CHARACTER: Burhan, a stout brown horned owl gentleman, brown and tan patterned feathers, cream facial disc and chest, short ear tufts, large amber yellow eyes, small grey hooked beak. Black peci cap, round brown rimmed glasses. Long sleeve brown and gold batik shirt with a diagonal parang style pattern and navy accents, a pen clipped in the left chest pocket, silver wristwatch on the left wrist. Black trousers, black leather shoes, feathered wing tips shaped like hands, brown tail feathers showing below the shirt hem. Dignified, slightly professorial posture. Reference: burhan_front.png, burhan_34.png.
ACTION: standing in the front doorway, a brown work bag in his right wing-hand, adjusting his glasses with his left wing-hand, stern look.
SETTING: Indonesian family living room, doorway angle, late afternoon. Reference: ruang_tamu_doorway.png.
LIGHT: warm window light from screen right, gentle rim light on his ear tufts.
KEEP: same face, glasses, peci and batik pattern as the references.
AVOID: extra characters, text, logos, distorted hands, realistic photo look.
```

**Shot 5 (Junior)**
```text
STYLE: [series style block, verbatim]
SHOT: medium close-up, eye level, character center-left, vertical 9:16.
CHARACTER: Junior, a lanky white rooster, big red comb and red wattles, yellow beak, small round glasses with thin dark frames. Red varsity jacket with red and white striped collar, cuffs and hem and a yellow letter "J" patch on the left chest, over a black t shirt. Blue jeans with rolled cuffs, white sneakers, white feathered wing tips shaped like hands, long dark teal green tail feathers. Energetic, clumsy, overconfident body language. Reference: junior_front.png, junior_34.png.
ACTION: turning toward the camera with a big confident thumbs up, a brown batik shirt draped over his other arm; a phone on a tripod with a ring light beside him.
SETTING: Indonesian family living room, sofa-front angle, a clothes rack of batik shirts behind him. Reference: ruang_tamu_sofa_front.png.
LIGHT: ring light glow on his face from screen right, warm window light.
KEEP: same face, glasses, jacket and the yellow "J" patch on the LEFT chest.
AVOID: bare chicken feet, extra characters, text, logos, distorted hands, realistic photo look.
```

**Shot 15 (Burhan + Betty)**
```text
STYLE: [series style block, verbatim]
SHOT: medium two-shot, eye level, Burhan screen right, Betty screen left, vertical 9:16.
CHARACTER: [Burhan visual_dna, verbatim]. [Betty visual_dna, verbatim]. References: burhan_front.png, betty_front.png, lineup.png.
ACTION: Burhan frozen stiff holding a phone, a single cartoon sweat drop on his forehead. Betty beside him covers her bill with both wing-hands, eyes wide.
SETTING: Indonesian family living room, reverse-from-sofa angle. Reference: ruang_tamu_reverse.png.
LIGHT: warm late afternoon window light.
KEEP: Burhan taller than Betty as in the lineup; same outfits as the references.
AVOID: extra characters, text, logos, distorted hands, realistic photo look.
```

**QC focus for this cast** (from the bible's consistency rules): Junior's yellow "J" on every shot; Junior always in white sneakers (never use the falling-pose panel as a reference); Burhan's parang batik and peci; Betty's dusty rose hijab and cream embroidery; heights against the lineup.

### GATE 2: keyframe grid

```text
[GATE 2] S01E01 "Batik Vintage" is waiting for keyframe review
Shots: 16 (shot 7 is an insert of the phone screen, text added in edit)
Grid: episodes/S01E01/keyframes/contact_sheet.png
Reply: APPROVE ALL | REDO <shot numbers> with notes | HOLD
```

## 6. `animation` — AI Animator (by hand in Phase 1)

One action and one camera move per clip; dialogue close-ups use subtle motion so faces stay on model. Video is made only for keyframes approved at Gate 2.

| Shot | Motion prompt |
|------|---------------|
| 1 | Junior shakes the batik shirt toward the phone, talking excitedly; static camera |
| 2 | Burhan stops mid-step in the doorway, his bag swings once; slow push-in |
| 6 | Burhan's eyes widen sharply; quick push-in |
| 8 | Betty snatches the phone off the tripod, Junior reaches after it; static camera |
| 11 | Burhan adjusts his glasses, the corner of his beak lifts slightly; slow push-in |
| 15 | Sweat drop slides down Burhan's forehead, Betty slowly covers her bill; static camera |
| 16 | Burhan closes his eyes and inhales; very slow push-in |

## 6. `voice` (parallel) — Voice Director with ElevenLabs

### Casting cards

```yaml
character: Betty
voice_id: Betty            # name of the saved ElevenLabs voice; store its voice ID
age_read: 40s
texture: warm, quick, expressive; pitch rises when she panics
rate: 3.0 words per second  # ⚠️ Assumption
signature: stretches "Ya ampun, Mas..."
test_line: "Ya ampun, Mas... baju kotor kok ditaruh di sofa lagi?"
```

```yaml
character: Burhan
voice_id: Burhan
age_read: 40s
texture: deep, calm, slow, formal; short sentences
rate: 2.2 words per second  # ⚠️ Assumption
signature: a pause after "Dengar, Mas..."; stretches "Junioooor" when angry
test_line: "Dengar, Mas. Hemat pangkal kaya."
```

```yaml
character: Junior
voice_id: Junior
age_read: high-school boy
texture: bright, cheerful, fast, casual slang
rate: 3.3 words per second  # ⚠️ Assumption
signature: "Tenang aja, Yah!"
test_line: "Tenang aja, Yah! Bisnis ini pasti cuan."
```

**Voice source** ⚠️ Assumption: voices designed in ElevenLabs Voice Design from the casting cards (no actor yet). Generate a few previews per character speaking its test line, pick one, and save it under the character's name; that voice ID is the character's `voice_id` for every episode. If you clone a real voice actor later, get their written consent first.

### ElevenLabs line sheet

One generation per line, with the character's saved voice, language Indonesian. Audio tags in square brackets (for example `[excited]`, `[whispers]`, `[sighs]`) direct the delivery on ElevenLabs' expressive model (Eleven v3) and are not read aloud; on other models, leave them out.

| File | Voice | Text |
|------|-------|------|
| `shot01_Junior.mp3` | Junior | [excited] Batik vintage, Kak! Motif parang, cuma seratus ribu! |
| `shot03_Betty.mp3` | Betty | [shocked] Ya ampun, Mas... itu kan batik Ayah! |
| `shot04_Burhan.mp3` | Burhan | [slowly, stern] Dengar, Mas. Itu seragam dinas Ayah. |
| `shot05_Junior.mp3` | Junior | [confident] Tenang aja, Yah! Udah laku tiga! |
| `shot06_Burhan.mp3` | Burhan | [startled] Tiga?! |
| `shot08_Betty.mp3` | Betty | [panicked] Bu Ida pengajian yang beli? Nanti dikira kita bangkrut, Yah! |
| `shot09_Junior.mp3` | Junior | [casual] Bukan bangkrut, Bu. Ini namanya cuan. |
| `shot10_Burhan.mp3` | Burhan | [quietly, impressed] Enam ratus ribu... |
| `shot11_Burhan.mp3` | Burhan | [businesslike] Yang motif parang kemurahan, Mas. Naikkan jadi dua ratus. |
| `shot12_Junior.mp3` | Junior | [amazed] Ayah... mau jadi partner bisnis? |
| `shot13_Burhan.mp3` | Burhan | [formal] Ayah cuma tidak mau batik bagus dijual murah. |
| `shot14_Junior.mp3` | Junior | [sheepish] Yah... yang laku tadi... termasuk batik buat upacara besok. |
| `shot16_Burhan.mp3` | Burhan | [slowly, dangerously calm] Junioooor. |

Generate two or three takes of each line and keep the best; save the kept files to the episode's `audio/` folder.

### Music and SFX cue sheet

```text
00:00  SFX room tone, living room; MUSIC upbeat playful "jualan" loop, ducked under dialogue
00:04  SFX door creak (shot 2), MUSIC dips
00:14  SFX notification pings over the comment insert (shot 7)
00:36  MUSIC drops out under "Enam ratus ribu..." (shot 10)
00:41  MUSIC comes back lighter, a sly pizzicato (shot 11)
00:55  MUSIC cut to silence on "upacara besok" (shot 14)
00:59  SFX cartoon sweat-drop "plink" (shot 15)
01:02  MUSIC tension sting on "Junioooor", hard stop on the cut to black
```

**Lip-sync:** shots 1, 3, 4, 5, 9, 10, 11, 13, 14, 16 (on-camera lines). No lip-sync on 2, 6 (a single word on a close-up reaction, sync by eye), 7, 8 (Betty half turned away), 12 (two-shot, line can play as off-screen), 15.

## 8. `edit` — Episode Editor (CapCut by hand in Phase 1)

- 1080×1920, 30 fps. Dialogue first, then cut picture to the lines; trim silent beats to under 3 s.
- Subtitles burned in, kept above the bottom platform UI and clear of the right-side buttons; same font every episode.
- Comment text on shot 7 added in the edit.
- End card, last 2 s: *BERSAMBUNG*, with *Part 2* as the cover text for the next episode.
- Loudness about -14 LUFS.

### GATE 3: final cut

```text
[GATE 3] S01E01 "Batik Vintage"  ~1:08  1080x1920
File: episodes/S01E01/final/S01E01_final.mp4
Checks: no gap over 3 s, subtitles match the dialogue, every "J" on Junior's jacket correct,
end card present
Reply: APPROVE | NOTES <timestamp + note>
```

## 9. `publish` — Series Publisher

```yaml
episode: S01E01
title: "Keluarga Jagoan Part 1: Batik Vintage"
cover_text: "BATIK AYAH DIJUAL LIVE"
caption: |
  Kalau anak kalian jualan barang kalian tanpa izin, marah atau malah jadi partner? 👀
  Part 2 ada di playlist "Keluarga Jagoan".
  #keluargajagoan #dramakartun #animasiindonesia #komedikeluarga
pinned_comment: "Tim Ayah atau Tim Junior? Part 2 besok jam 19.00 🔥"
ai_label: false     # ⚠️ Assumption: clearly cartoon; confirm once per season
schedule:
  tiktok: "<release date> 19:00 WIB"
  reels:  "<release date> 19:15 WIB"
  shorts: "<release date> 19:30 WIB"
playlist: "Keluarga Jagoan"
```

| | TikTok | Instagram Reels | YouTube Shorts |
|---|---|---|---|
| Title / cover | Cover text *BATIK AYAH DIJUAL LIVE* | Caption first line is the question | Title `Ayah Pulang, Batiknya Dijual Live! 😱 Keluarga Jagoan Part 1` |
| Series navigation | Add to profile playlist *Keluarga Jagoan* | Pin as the first Reel; Stories teaser of shot 14 with a poll: *Junior bakal dihukum apa?* | Playlist *Keluarga Jagoan Season 1*; link Part 2 as the related video once live |
| Hashtags | 4 from the caption | 4 from the caption | `#keluargajagoan #animasi` |

## 10. `review` — Trend & Insight Analyst (48-72 hours later)

```markdown
# Review S01E01 (live 72 hours)

| Metric | TikTok | Reels | Shorts |
| --- | --- | --- | --- |
| 3-second hold | | | |
| Average watch time (of ~68 s) | | | |
| Completion | | | |
| Shares per 1,000 views | | | |
| Comments per 1,000 views | | | |

**Drop-off**: <timestamp> → shot <n>
**Comment themes**:
**Lessons (proposed, promote to the bible after 2 episodes)**:
1.
**Hook bank entry**: "Caught mid-sale by a parent" | "Batik vintage, Kak!" | E01 | <hold %>
```

## Open Decisions

1. Designed ElevenLabs voices or cloned voice actors (with written consent) for Betty, Burhan and Junior.
2. Image and video engines to standardize on for Phase 1.
3. Release day and cadence; the 19:00 WIB stagger is a starting point.
4. Whether Bu Ida (pengajian friend) becomes a recurring side character with her own sheet.
