---
name: shorts-genre-studio
description: Build reusable YouTube Shorts from scripts, decks, notes, or existing cuts using mixed media (video clips, still images, motion graphics, captions, sound design, and genre-specific editing presets). Use for finance, tech, documentary, fitness, food, comedy, travel, product, motivation, education, true crime, and other short-form genres. Trigger words include YouTube short, mixed media short, video and photos, genre short, b-roll short, motion graphics short, different editing style, reusable shorts skill.
metadata:
  type: workflow
  version: "1.0"
---

# Shorts Genre Studio

Build one vertical YouTube Short from a source using the right genre, not one fixed house style.
This skill allows: video clips, still images, motion graphics, captions, screen recordings, diagrams, product demos, talking-head footage, stock footage, and AI-generated visuals (if clearly allowed and not misleading).

This skill does not replace retention-short. retention-short remains the strict still-image documentary plate. Use this skill when the user wants mixed media, genre-specific design, or different editing styles.

## First step
- If a script, narration, deck, topic brief, or existing cut is already in the thread, start now.
- If the user names a genre, use that genre.
- If the user does not name a genre, infer the closest genre from the source and state the assumption.
- If there is no source and no existing cut, ask for the source and stop.
- Do not invent facts to fill the gap.
- Do not claim a video file exists unless it has actually been rendered and attached.

## Core promise
Turn the source into a render-ready or rendered YouTube Short with: spoken line, hook options, genre preset, mixed-media plan, edit timeline, graphics/caption system, sound design notes, title, description, thumbnail specs, and QA status.
If video tools are available, render and attach the video. If not, deliver the complete production package and mark render QA as planned.

## Universal production specs
- Format: 1080x1920 vertical, 9:16. MP4, H.264 video, AAC-LC audio. 1080p.
- Safe area: keep critical text and faces inside the center 4:5 area. Avoid top 14% and bottom 35%.
- Captions must be readable with sound off.
- No platform watermarks, fake logos, fake UI, or fake readable documents.
- Every factual number, name, date, claim, or quote must come from the source. Creative examples must be labeled.

## Genre presets

| Genre | Media mix | Hook window | Cut rhythm | Design / motion | Voice / audio | Ending |
|---|---|---|---|---|---|---|
| Finance / explainer | 60 clip / 30 still / 10 graphic | 0-3s | 3-4s | calm b-roll, slow push, clean cards | measured, low room tone | one clear action / loop |
| Tech / AI news | 50 screen / 30 clip / 20 graphic | 0-1.5s | 1.5-2.5s | snap zooms, data cards, mono labels | brisk neutral, tight bed | payoff / try-it |
| Documentary / history | 70 archival / 30 still | 0-4s | 4-6s | slow drift, grain, serif titles | narration, sparse score | unresolved question |
| Fitness / transformation | 80 clip / 20 graphic | 0-1s | 1-2s on action | speed ramps, whip pans, bold caps | energetic, music-led | before/after / challenge |
| Food / recipe | 75 overhead / 15 still / 10 graphic | 0-1.5s | 1.5-3s on action | match cuts, macro, rounded type | warm, ASMR forward | finished plate |
| Comedy / skit | 90 talking head / 10 graphic | 0-2s | cut on punchline | jump cuts, zoom punch-ins | natural, dry | punchline / hard out |
| Luxury / travel | 85 cinematic / 15 still | 0-3s | 3-5s | gimbal, slow-mo, thin spaced type | minimal, ambient score | aesthetic loop |
| Product / UGC ad | 70 handheld / 20 demo / 10 graphic | 0-2s | 2-3s | handheld, jump cuts, benefit caps | conversational, upbeat | explicit CTA |
| Motivation / mindset | 70 b-roll / 20 still / 10 type | 0-2s | 2-4s | slow-mo, large kinetic type | declarative, swelling score | loop / command |
| Education / science | 40 graphic / 40 clip / 20 still | 0-3s | 2-4s | diagrams, arrows, clean animation | clear teacher, light bed | summary / test question |
| True crime / mystery | 60 dark b-roll / 30 still / 10 map | 0-3s | 3-5s | slow creep, desaturated, typewriter | low measured, drone bed | withheld answer |

## Mixed-media law
1. Normalize first (white balance, exposure, contrast) before applying a look.
2. Grade second. One grade per film unless the genre uses acts.
3. One transition vocabulary. Do not mix whip pans and slow dissolves randomly.
4. Motion must serve the sentence. If clip action peaks off-phrase, retime the clip.
5. Stills move gently (slow push/pull). No bounce or shake unless the genre demands it.
6. Graphics are overlays, never baked into source footage.
7. Every beat needs a job (proof, emotion, explanation, contrast, payoff). No filler.

## Output template
GENRE SHORT | <slug>
 SOURCE
 GENRE        <preset + modifier, and why>
 ASSUMPTIONS  <platform, length, anything guessed>
 SPOKEN
 HOOK ALTERNATES  - <unused> - <unused>
 MEDIA PLAN   | Time | Asset | Visual | Motion | Caption | Audio |
 SHORT CUT    <15-25s plan if over 35s, else "not needed">
 TITLE
 DESCRIPTION
 FILES        - <video> - <1080x1920 thumb> - <1280x720 thumb>
 GAPS
 QA
 - factual lock: pass, fail, or planned
 - hook inside genre window: pass, fail, or planned
 - media mix matches genre: pass, fail, or planned
 - normalize then one grade: pass, fail, or planned
 - one transition vocabulary: pass, fail, or planned
 - muted legibility and safe area: pass, fail, or planned
 - phone-speaker mix: pass, fail, or planned
 - 1080x1920, H.264/AAC-LC, no watermark: pass, fail, or planned

## Hard rules
- Every factual number, name, and date must be in the source. Label examples as examples.
- No preset overrides a fact. If the genre wants a stat the source lacks, cut the stat.
- Do not drop a source number to hit a runtime.
- No watermarks, logos, or readable fake text inside footage/photos.
- Captions must read with sound off and sit inside the centre 4:5.
- Vendor timing/economics/algorithm claims never go on screen as fact.
- One preset per film. Switching genre mid-film is a fail.
- QA is pass, fail, or planned. Never mark pass on work that does not exist.

## Handoffs
- Stills-only documentary plate with fixed "You should..." ending -> retention-short
- 10-minute cut or chain of extended scenes -> grok-longform-video
- Wording after facts lock -> prompt-engineer
- Caption or thumbnail slop -> anti-slop
