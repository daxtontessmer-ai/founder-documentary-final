# Reel Copier Build Log

Built from the git history of the `daxtontessmer-ai/reel-copier` GitHub repo, all branches. Times are Central Time.

- First commit: 2026-10-29
- Last commit: 2026-12-04
- Total commits: 406
- Days with commits: 19
- Merged pull requests: 2
- Branches: `origin/Archive`, `origin/chatgpt`, `origin/claude`, `origin/claude-loop`, `origin/claude-merged-main`, `origin/claude-sharp-ramanujan-lwrnzy`, `origin/cloud-1`, `origin/cloud-snapshot`, `origin/cursor/bring-main-up-to-claude-0add`, `origin/cursor/codespaces-reel-ui-97a2`, `origin/cursor/ignore-generated-previews-0add`, `origin/cursor/phone-remote-access-e126`, `origin/iterate-dec4`, `origin/iterate-dec4-claude`, `origin/main`, `origin/master`, `origin/second-reel-dec4`, `origin/second-reel-dec4-claude`, `origin/third-reel-dz-indltsgq`, `origin/ui3-creator`

## Commits per day

| Date | Commits |
|---|---|
| 2026-10-29 | 20 |
| 2026-10-30 | 29 |
| 2026-10-31 | 1 |
| 2026-11-02 | 26 |
| 2026-11-03 | 56 |
| 2026-11-04 | 42 |
| 2026-11-05 | 28 |
| 2026-11-06 | 51 |
| 2026-11-07 | 7 |
| 2026-11-09 | 5 |
| 2026-11-10 | 6 |
| 2026-11-12 | 6 |
| 2026-11-15 | 1 |
| 2026-11-16 | 10 |
| 2026-11-25 | 6 |
| 2026-11-29 | 13 |
| 2026-12-01 | 1 |
| 2026-12-03 | 1 |
| 2026-12-04 | 97 |

## Full log

### 2026-10-29 (20 commits)

- 15:54 `51a50e1` Layer 1 (MVP): hard-cut detection with timeline web app
- 16:43 `8248824` Reorganize: freeze Layer 1 into phase-01-layer1-cuts/
- 16:58 `422bddd` Layer 1b: template slots, drop-in, preview, beats, end card, render
- 17:28 `2061106` Layer 2: hook pattern
- 17:33 `8d0e8ec` Log Layer 3 WIP session
- 17:33 `226ebdc` WIP Layer 3: stopped at usage limit
- 18:46 `60c868b` Log Layer 3 session
- 18:46 `270eead` Merge Layer 3: loop point
- 18:46 `e6f0a04` Layer 3: loop point
- 20:09 `5699a84` Layer 4: photo/video slot labels + carousel add-on
- 20:21 `56a4527` Log Layer 4 session
- 20:21 `34cdbf3` Merge Layer 4: photo/video + carousel
- 20:54 `3baf57e` Layer 5: on-screen text as editable placeholders
- 20:59 `fee661c` Log Layer 5 session
- 20:59 `45e8d3d` Merge Layer 5: on-screen text
- 21:08 `3237dad` Log Layer 6 WIP
- 21:08 `fa6bf96` Layer 6 WIP (hit 5-hour limit)
- 23:52 `737b170` Log Layer 6 session
- 23:52 `59d8607` Merge Layer 6: voiceover sections
- 23:52 `13b4487` Layer 6: voiceover sections

### 2026-10-30 (29 commits)

- 00:16 `5235510` Log Layer 7 session
- 00:16 `4db0a26` Merge Layer 7: cover frame
- 00:16 `9ac0373` Layer 7: cover frame
- 01:24 `4b8c2b3` Log Layer 8 session
- 01:24 `22cee7e` Merge Layer 8: sound effects
- 01:24 `9ed1c50` Layer 8: sound effects
- 01:43 `f5a5b4c` Log Layer 9 WIP
- 01:43 `bcdf0af` WIP Layer 9: zoom (hit usage limit)
- 05:16 `375d47d` Log Layer 9 session
- 05:16 `6ab84b9` Merge Layer 9: zoom
- 05:16 `30d6602` Layer 9: zoom
- 08:40 `e3a6ef7` Log Layer 10 session
- 08:40 `162bd57` Merge Layer 10: layouts
- 08:40 `36d17a5` Layer 10: layouts
- 08:52 `025e915` Log Layer 11 WIP
- 08:52 `a98cb21` WIP Layer 11: transitions (usage limit)
- 12:30 `fcefebb` Log Layer 11 session
- 12:30 `00300bb` Merge Layer 11: transitions
- 12:30 `6db022d` Layer 11: transitions
- 13:54 `1b970a7` Log Layer 12 session
- 13:54 `a549474` Merge Layer 12: color
- 13:54 `182c0cd` Layer 12: color
- 14:34 `fabef0f` Log Layer 13 WIP
- 14:34 `40afabd` WIP Layer 13: text animation (usage limit)
- 15:32 `59cd4d0` Log Layer 13 session
- 15:32 `9d5b999` Merge Layer 13: text animation
- 15:32 `4db6a14` Layer 13: text animation
- 23:14 `5abe336` Add 5 UI variants (techy, simple, creator, wizard, storyboard) on the Layer 13 backend
- 23:15 `2d4c293` Add 5 UI variants (techy, simple, creator, wizard, storyboard) on the Layer 13 backend

### 2026-10-31 (1 commits)

- 21:03 `793e316` Refine-1 session 1: L13 textanim chunking/speed, cache+parallel template, L4/L6/L8/L10 tuning

### 2026-11-02 (26 commits)

- 18:50 `7cdc881` Snapshot refine-1 WIP + target reels
- 18:55 `f44dca8` Update targets/GAPS
- 19:07 `ed9fdb1` Update targets/GAPS
- 19:13 `e751f61` Phase 16 (cloud-1): exact-remake analyzer, plates, renderer, verifier (WIP)
- 19:25 `4a99365` Text detector: whole-word onsets, glyph check, onset-only blobs
- 19:28 `6ed0a8f` Top priority: edit-template system (layers/overlays/PiP/transitions + slot UI)
- 19:31 `250d418` Merge remote-tracking branch 'origin/cloud-snapshot' into cloud-1
- 19:33 `ea5f4b3` Verify: scene cuts by pts; log DboT run 1 scores
- 19:34 `8c7b71c` UI: pill per template with dropdown sections
- 19:36 `72b8296` Merge remote-tracking branch 'origin/cloud-snapshot' into cloud-1
- 19:48 `979be79` Edit template: typed transitions (inset/panels/cutout/whip/flash/fade), photo/video slots, speed ramps, renderer with fills, grade, export; DboT template
- 19:53 `661b50a` Pill UI + server for edit templates; layer report in verify; DboT template verified
- 20:11 `0757c07` Overlay/PiP layer detection (segment-median boxes, independence, A-roll groups, appearances), overlay plates, clean A-roll plates under overlays
- 20:38 `13f0f53` Overlays: trim boxes to content vs base background, split at inner edges, keyframed position jumps, merged appearances; verify: scene-score hysteresis, per-layer content match
- 20:57 `2b65958` Overlay plates: fit keyframed boxes to the first size; cap fitted font size
- 21:04 `6fb0764` Text: outlined-white caption class + outline rendering; drop OCR fragments and text inside overlay graphics
- 21:20 `04d49a8` Text detector: per-component bounding slices (was full-frame ops per blob)
- 21:33 `dfa7b77` Text OCR in parallel with candidate prefilter; faster verify OCR on tall frames
- 21:51 `dca8390` Log De_AqYOTedK template run 3; user-media test render
- 22:21 `b7f17b1` DfBga template (analysis files, thumbs)
- 22:33 `0fcf9ee` DfBga template: original fills
- 22:36 `901ea90` Text detector: debug mode returning all candidates
- 22:53 `d224da5` Text: merge pop-in fragments, local-contrast white mask, multi-variant OCR (thinned strokes)
- 22:58 `63a3fd1` Text OCR: skip extra variants for junk blobs
- 23:16 `5b85148` Verify OCR: word blobs read one by one with thinned strokes, top-hat white mask
- 23:46 `2f0b017` OCR: skip line-shaped crops (tesseract took seconds on them)

### 2026-11-03 (56 commits)

- 00:21 `9f950d2` Log DfBga run 4
- 00:21 `4f57297` Pin tesseract to one thread (parallel workers were oversubscribing cores 4x)
- 00:51 `dbd88e7` Verify: transcript OCR match (order + timing, plausible tokens, one-letter tolerance); text: dedupe colour classes, keep rejected candidates
- 00:52 `dad3357` UI: rejected text candidates with Restore
- 01:35 `5daa914` README: edit templates and the pill UI
- 01:35 `06062de` A-roll needs 3+ slots, no layers during matte transitions; DboT rebuilt; UI screenshots; log run 5 + status
- 03:47 `446b54d` Text: caption track (one word at a time in a band), build-up intro words from per-pixel onsets, lexicon check, captured glyphs; graphic overlay layers; transcript compare ignores apostrophes + fuzzy pass
- 04:23 `b9787c7` DfBga: glyphs re-captured at the default threshold (consistent with template.json)
- 04:23 `1b3923a` Glyph capture threshold env knob; verify reader retries plain/psm8 on low confidence; UI: font 'original (captured glyphs)', falls back to a font when the word is edited
- 04:25 `f51563a` Verify: drop the retry reader (it lowered transcript F1 to 0.81 vs 0.85; more noise words on both sides)
- 05:01 `ff60358` Templates: De_Aq caption words + arrow/labels graphic layer; text lists re-cleaned (work in progress, re-render running)
- 05:01 `7ed3a45` Captions: band from words another detector read (talking-head shirt swamps onsets), per-reel caption font; stricter caption word rule; graphics must come/go inside a shot and stay small
- 05:27 `2a6c9ba` Verify OCR: 1080x1920 frames read at full size; outlined-white captions read as their own mask
- 05:38 `12b9a10` CLOUD_LOG: run 6 scores and status
- 05:48 `28a9ca2` DboT regression PASS with current code (lone-letter text rejected); UI checked on all three pills; log
- 12:15 `47c88bc` Own-clips test: render each template with synthetic clips (inverted twice) and check leftovers, layout, mattes, overlays, whip, fade, speed; portable assets; De_Aq graphic layer drawn-only, inset 5/6 boxes measured; templates ship with empty slots
- 12:37 `305159f` Add sample user clips (private) and own-clips test notes for cloud-2
- 12:41 `f1a8868` Beat snap: on-beat cuts move to a swapped song's onsets (transitions rigid, slot contents stretched); render/CLI/UI option; own-clips --song check (DboT 14/14 cuts on the new beats, all edit checks pass); --swap-offset now applied
- 12:42 `8bf0768` CLOUD_LOG/README: run 7 (own-clips test, portable templates, beat snap)
- 12:49 `d889fe8` Verify OCR: rapidocr reader when tesseract is not installed (OCR_READER overrides)
- 12:50 `11918ed` Auto mode: one command fills a template from a clips folder (talking-head A-roll, best parts, subject crops), user-cut cut-out mattes, self-contained templates (audio, fonts), beat snapping, cover/compare/contact sheet
- 12:55 `0b73c26` OCR transcript: keep reading order, count words split differently by the reader (spaces removed) on their own side
- 13:02 `1788baa` CLOUD_LOG: run 7 regressions (De_Aq, DfBga PASS) and rapidocr OCR scores
- 13:06 `982467b` DfBga template: reference resolved to targets/, looks from rebuilt plates
- 13:14 `ef152d8` Auto mode in the pill UI (drop many clips, words box, Render auto-fills), best-part pick on single drops, De_Aq arrow-only graphic + editable outlined labels with colour emoji, templates ship without original words, proof renders with Daxton's clips, regress.py
- 13:27 `c978150` Beat snapping: beats + half-beat grid, short songs loop; README: zero-touch section
- 14:23 `0697399` Text: caption re-split, measured caption outlines (De_Aq), caption line boxes; robust symmetric transcript OCR check (sabotage-tested); copy pipeline runs them and ships self-contained, word-free templates. Regression: all three PASS
- 14:37 `b413b02` Add 4th target Reel DdttsZCqYA5 (Daxton, Nov 3)
- 14:38 `19c44d7` Add 6th target Reel DeDAuufgn2C (Daxton, Nov 3)
- 14:38 `7e7c9bd` Add 5th target Reel DZ0du4_x9jX (Daxton, Nov 3)
- 14:39 `c9dd57f` Add 7th target Reel DdTe6VgI2Zh (ender pearls, Daxton, Nov 3)
- 14:44 `f3b96c9` Add photo carousel DdVZdOfkQZX and Reel DZ-InDltsgq (Daxton, Nov 3)
- 14:45 `f004dc1` DboT: three staggered tilted panes before the expand (measured frame by frame), pane-count regression, polygon-first matte fitter; own-clips check for user-cut mattes; no-person cut-outs use the clean wipe; proofs re-rendered; log
- 14:46 `424f72c` Daxton's notes: new targets, carousel, three-pane fix
- 14:50 `c42d761` Merge origin/cloud-2 (auto mode) into cloud-1; cloud-2 beat grid kept as remake/beatgrid.py for autorun
- 15:18 `f4ca21e` ChatGPT review round 1 (DboT) + review protocol
- 15:21 `383a310` DboT three panes (Daxton feedback): panels matte fitted per pane (1/2/3 panes at 296/298/300), pane-count check in regression + auto self-checks; own-clips test checks the mattes actually drawn (user cut-outs); segment rejects flat strips; OpenCV 5 has no face cascade: shipped Haar XMLs, graceful fallback, requirements.txt pins OpenCV 4, setup_env.sh; auto-proof re-rendered
- 15:23 `811d15f` Carousel templates (layout seams, card, labels via detail OCR, grade), carousel CLI + regression (16/16 PASS); game HUD effects module (pearls/teleport, nametags+hearts, typewriter titles, chat)
- 15:23 `04d0400` Daxton: fix review items generally, permanent checks
- 16:43 `eb13605` Fix ChatGPT round-1 items in the pipeline (hidden cuts in motion, short reveals, multi-pane quads, no invented ovals, dissolve classifier, A-roll grouping, 2D whips, HUD gating); permanent structure checks (cut recall/precision, per-transition type/layers/IoU) sabotage-tested; DboT re-copied from scratch; response + LESSONS.md
- 16:50 `3c4b7c4` Carousel pill in the UI (drop photos, labels box, Auto-fill & Export, per-panel drop with subject crop); labels must be the user's; graphic-layer labels become editable text items generically; HUD render check; HUD shots prefer people
- 17:07 `2fd5d45` DboT re-copied from scratch with zoom keyframes (pull-backs), 2D whips; regression/own-clips/auto all PASS; carousel template; response item 1 fixed; LESSONS 10-11; README
- 17:10 `ec89d74` Carousel auto-proof (Daxton's photos + sharp video stills, sample labels); stills ranked for sharpness/steadiness
- 17:13 `ff01bc6` Regression: all three PASS (De_Aq OCR 0.929, DfBga 0.978); text reader uses rapidocr without tesseract; regress.py covers every template; CLOUD_LOG run 8
- 17:37 `737326e` DfBga re-copied from scratch: regression PASS (OCR 0.926, structure 1.0/1.0); auto-proof re-rendered; reveals must match the next shot closely and differ outside (no matte under a static UI); graphic labels read from the reel frame with dictionary glyph matching
- 17:54 `d012a09` Matte transitions validated on both halves (no matte under a static UI, no inset for a tinted cut); cuts under static layers; game hurt-flash effect; LESSONS 12-13
- 18:21 `b414c68` Daxton feedback 2: subject cut-out transitions + three-pane formatting
- 18:28 `0030daa` De_Aq re-copied from scratch (cut under the phone UI at 14.6 s, labels split automatically, caption outlines): regression PASS (OCR 0.962, structure 1.0/1.0); auto-proof re-rendered
- 18:51 `f26f2b9` Feedback 2: cut-outs trace the person with a local segmentation model (DeepLab-v3 via OpenCV DNN, no ovals ever), panes fitted as real 4-corner quads; checks: cutouts_trace_person, pane corner error; tests/test_sabotage.py 9/9; DboT re-copied, regression/own-clips/auto PASS
- 18:56 `083bd42` CLOUD_LOG: new-target progress at end of run 8
- 18:56 `8461122` New targets groundwork: canvas (footage box on plain bars, e.g. DeDAu black card) detected by copy, Boxed slot render, auto crops to the box aspect; overlay box union check vectorised (copy hung 25+ min on busy footage, now 10 min total). Canvas render path not yet verified; DeDAu template not committed (bogus bar overlays, static caption missed)
- 19:02 `e9dd46f` ORGANIZE_OUTPUTS: every render/compare/original also goes in top-level ALL VIDEOS/ (Daxton)
- 19:14 `be27fec` ALL VIDEOS/ folder (originals, remakes, side-by-sides, newest prefixed, README, backfilled incl. older versions from history), published automatically + in_all_videos check; DdTe6VgI2Zh (ender pearls) template + first auto-proof; people tracked with the person model; tidy command
- 19:36 `0a3f294` No matte for a short shot of its own (A-or-B residual), reveals >= 3 frames, atomic renders, HUD tracking eased for blurry footage; LESSONS 17-18; CLOUD_LOG runs 9-10
- 20:17 `65130c2` Merge origin/cloud-2 (ALL VIDEOS, feedback 2, carousel, ender pearls) into cloud-1; canvas/Boxed work kept
- 20:32 `e91e247` ChatGPT review round 1: DdTe6VgI2Zh (4/10)

### 2026-11-04 (42 commits)

- 00:09 `d1c7895` DeDAuufgn2C template (footage box on a black card + static serif caption): canvas detected first and used by grouping, scene/structure cuts and slot zooms; static-text pass (statictext.py), RapidOCR recognizer-only, row reading order, glyphs on plain cards; own-clips canvas-aware (+ --song restored); regress all 6 PASS, sabotage 15/15; auto-proof; LESSONS 19-20
- 00:09 `6a97e3f` Merge remote-tracking branch 'origin/cloud-1' into cloud-2
- 00:27 `e276eec` ChatGPT review round 2: DeDAuufgn2C (7.5/10), De_AqYOTedK own-clips (4/10)
- 00:33 `df7cee4` Merge remote-tracking branch 'origin/cloud-1' into cloud-2
- 00:33 `3f108eb` Person model runs on LiteRT (OpenCV's TFLite import gave garbage masks; self_test); pearls as throw events (sprite detector, velocity tracker, held relative to the holder's box, free flight after release, landings); teleport arrival as a duotone person map; blocky bold titles sized from the line pitch; HUD bars kept in frame
- 00:53 `e70d39f` Text roles (main/label/footage text/specks), embedded posts over the A-roll with drawn app chrome, rebuilt graphic cards, layer_types check, motion-rank + sideways + disruption-aware clip picking, no fake talking head, camera pans as crop-pans, carousel ready-to-post export, upgrade command; LESSONS 21-25; sabotage tests 6-10
- 01:08 `a560754` Carousel: postable stills (sharp, steady, someone in them), photos for full-bleed slides, one label style, ready-to-post export (post/ + caption.txt + check); hidden cuts: an occluder crossing the lens is not a cut, no second cut in a cut's own blur; labels far apart on one line laid out separately
- 01:18 `cd957e6` De_Aq auto-proof re-rendered (posts over the A-roll + chrome, rebuilt cards, labels, text roles); DdTe6 auto-proof with pearl events + arrival duotone; responses to all three ChatGPT reviews; HUD skips frame-filling bodies; sabotage 25/25
- 01:32 `74d38a8` Static captions per span of shots (read on the clearest frame, whole-line OCR for small type), split-screen band = inset; CLOUD_LOG session 4
- 01:54 `b9532ce` DeDAu auto-proof re-rendered with motion-matched picking; static text seeks to its span
- 02:01 `5ef0634` DdTe6 auto-proof: all checks PASS incl. hud_drawn; photo slots of moving shots get a slow push-in
- 02:30 `a457720` DZ-InDltsgq template (split-screen layer at 9.67 s, band inset at 3.47 s); split detector; static caption polarity from the still ink; static-caption glyphs from per-pixel min over the span; words file lines -> caption rows; structure measure follows an old shot that keeps playing; inset search only next to the A-roll
- 02:51 `6b9d395` DdttsZCqYA5 template (11 shots, 3 static captions with captured glyphs) + auto-proof; DeDAu re-rendered (photo push-in)
- 02:57 `1796e8e` DZ-InDltsgq auto-proof (band inset + split screen on the user's clips); reel grade: a muted cinematic reel's colour applied to user clips; structure measure kept as before (the split-screen experiment broke DboT's cut-out measurements)
- 03:08 `2ae9fa2` insets: cheap margin gate before the box search
- 03:18 `b5086fd` DboT + DfBga auto-proofs re-rendered with the fixed person model and the new picker: all checks PASS
- 03:41 `3e7f5e5` Phrase captions segmented on their own beat; plain-colour slots are cards (never user footage, never A-roll); planner keeps cards; regress PASS: DfBga, DdTe6, DeDAu, Ddtts (OCR 0.903), DboT, De_Aq
- 03:42 `812103e` DZ-InDltsgq auto-proof with the reel's muted grade
- 04:09 `3e8d5c6` DZ0du4_x9jX template: 24 shots, 3 plain cards, 24 phrase captions (band segments, glyphs captured); read_segment for captions over moving/bright footage; LESSONS 26-28; sabotage test 11 (occluder)
- 04:50 `76d9c0f` DZ0du4_x9jX auto-proof (cards kept as cards, phrase captions from the words file): all checks PASS
- 05:10 `4b03dd0` DZ0du: title-card text read (any colour on the card), OCR 0.71 -> 0.83; auto-proof re-rendered; CLOUD_LOG run 13 + status table + open gaps
- 05:11 `c11bca0` read_segment: persistence parameter
- 10:06 `10a442d` DdttsZCqYA5 template (11 slots, held captions); passers-by are not hidden cuts; statictext per shot span (top-hat ink, polarity, stroke-walked on/off, cut snap), temporal-min glyphs for held captions, font pick on top-hat ink; row-shared size in user relayout; sabotage 19/19; auto-proof; LESSONS 21-22; logs
- 10:17 `dd06e12` Merge origin/cloud-1 (DdttsZCqYA5 template, same-scene hidden-cut test, held-caption glyphs) into cloud-2
- 10:18 `3d73f47` ChatGPT review round 1: DZ0du4_x9jX (4/10), DZ-InDltsgq (6/10)
- 11:01 `eda4d18` Merge branch 'cloud-2' of https://github.com/daxtontessmer-ai/reel-copier into cloud-2
- 11:01 `02c5068` Structure measure: a band inset beside an old shot that keeps moving is an inset (DZ-In 3.47 s)
- 11:08 `1b6edd5` DZ-In split screen goes full frame at 10.50 s (ChatGPT round 1 HIGH); regress DZ-In all PASS
- 11:12 `41a3edd` DZ-In auto-proof re-rendered (split screen full frame at 10.50 s, band inset measured as inset); response to ChatGPT round 1; ALL VIDEOS updated
- 11:27 `dc58c84` DdTe6: dropped items after the death are found and drawn (ChatGPT round 1 MED, last open item); auto-proof re-rendered
- 12:55 `b9d9ac7` DZ0du OCR transcript F1 0.831 -> 0.928 PASS: phrase captions by text detector, typed / zooming card lines, text_drawn check; auto-proof re-rendered
- 13:14 `0159af9` Auto-proofs re-rendered with this session's pipeline (DboT, De_Aq, DfBga, DeDAu, Ddtts): every self-check PASS incl. the new text_drawn; ALL VIDEOS updated
- 13:30 `cf3f49a` DZ0du review response: final regress numbers and frame evidence
- 13:30 `94a6110` CLOUD_LOG session 5 run 14: scores (all 8 templates regress PASS, DZ0du OCR 0.928, DZ-In structure PASS), status table, open gaps
- 16:29 `3fb57e8` Serve the pill UI from a GitHub Codespace
- 18:31 `7fa6ece` DZ0du captions: caption band read by OCR (band_track: 2x det+rec every 3rd frame, runs by text, frame-exact boundaries, overlapping pieces joined, majority read, letter-count polarity), typewriter words + cursor render, card text on its inkiest frame, captions_filled self-check, photo push-in on plate drift; words file one line per caption row; sabotage 14-15; LESSONS 31. Regress DZ0du: cuts 16/16, SSIM 0.989, OCR 0.887 (was 0.83)
- 18:39 `94c354a` UI 3 "Creator" is the main page (/), responsive desktop + phone; classic editor at /classic
- 19:10 `3a406cb` Merge pull request #2 from daxtontessmer-ai/ui3-creator
- 19:15 `cfc096e` Add current app-latest build (remake engine, web UI, server) with security hardening
- 19:18 `adad9ce` Merge cloud-1 (7fa6ece DZ0du band-OCR captions) into claude: conflicts resolved to main's reviewed DZ0du pipeline (OCR 0.928); cloud-1's band_track/_join_pieces/captions_filled/_typed kept as available helpers; both LESSONS entries kept; sabotage 38/38
- 19:19 `dd4b859` Merge current app-latest build (hardened server) into main
- 20:04 `ceed261` WIP (local only): uncommitted cloud-1 DZ0du tweaks found at start of run, 2026-11-04 19:14; superseded by claude adad9ce

### 2026-11-05 (28 commits)

- 00:20 `a84a62e` Ddtts stand-in font re-read (InterDisplay-Black -> SemiBold, OCR 0.903 -> 0.962), regress font gate (statictext.font_check, sabotage 15), regress plates tied to the template they were built from (De_Aq stale-plate FAIL); auto-proof re-rendered; LESSONS 38-39; all 8 reels regress PASS, sabotage 40/40
- 07:36 `1c6216f` PRIORITIES_NOV5.md: Daxton's new order (carried-over subject transitions, overlay layouts, then simple upload page)
- 07:36 `76c487a` Merge wip-ui-11050736 into claude (conflicts keep claude side)
- 07:36 `2788d8d` Merge wip-refine1-11050736 into claude (conflicts keep claude side)
- 07:36 `70a342e` Merge ui-variants-b into claude (conflicts keep claude side)
- 07:36 `c273464` Merge ui-variants into claude (conflicts keep claude side)
- 07:36 `9913902` Merge wip-cloud1-dz0du-1914 into claude (conflicts keep claude side)
- 07:36 `de801e0` Merge cloud-1 into claude (conflicts keep claude side; generated DZ0du glyph PNGs removed on claude stay removed)
- 07:36 `2f9cdc2` WIP: uncommitted UI variant changes saved Nov 5
- 07:36 `5704e38` WIP: uncommitted refine-1 local changes saved Nov 5
- 08:08 `1cd4a81` UI: cycle semi-technical status phrases while a reel copies
- 08:27 `a9afe71` Fix: copy no longer crashes when OCR engine (rapidocr) is missing
- 09:03 `512d757` Subject transitions as layers (band + traced subject + hand-off), plates through transitions, overlay layout catalog
- 10:38 `8f59e39` Merge branch 'claude-loop' into claude
- 10:38 `dc0ecd7` loop: leftover local changes before switching to claude (2026-11-05 10:38)
- 13:52 `4ad3996` Overlay layouts: panes come in one at a time like the template (reveal stagger), checked
- 14:09 `68f9a10` Overlay layouts: letterbox and framed 2/3-stacked collages from the templates, plain backdrop, checks
- 15:06 `401d151` Merge origin/claude (overlay layouts) into claude
- 15:06 `7c2c410` Cut-outs on user clips: snap the traced subject to the frame's edges (no see-through crowns)
- 18:08 `ab2d766` Simple upload/replace-clips page: pick template, upload, auto-assign, swap, render (/simple)
- 18:15 `afbe91e` Auto-fill: clips already on shots count as used (no replaying a hand-picked moment)
- 20:11 `777f74b` Simple page: permanent real-browser check (upload via file input, auto-assign, swap, pick, phone, no JS errors) 11/11
- 20:18 `f6bbaa1` ChatGPT review DboTvwWBLWT: 7/10 (up from 6/10) on Nov 5 PM cut-out render
- 21:16 `7e65015` Merge remote-tracking branch 'origin/claude' into claude
- 21:16 `98422f1` DfBga review: build-up quote keeps sentences, word-based size tiers, one outline per block; calm shots get calm footage; soft caption halo
- 21:22 `986052c` Subject reveals keep the original's subject type and size: object reveals and off-size people use the original's silhouette snapped to the user's frame; planner asks for no person on object reveals; type/size/shape checks (LESSON 50, sabotage 24)
- 21:29 `82d3615` DboT PM review: plain cut-outs keep the real traced person (area gate only in layered reveals); hand-picked moments are a hard reservation (check 22); re-rendered auto-proof (subject_layers 7/7); response to ChatGPT 7/10 review
- 21:47 `cadf258` Add Editing Skills pills to the creator UI

### 2026-11-06 (51 commits)

- 00:16 `c0b3cc6` DboT 11.60 s: an inset whose subject breaks out of the box is a layered reveal (breaks_out, boxed person rule, find_box in the measurement, refit --layers migration); auto-proof re-rendered (subject_layers 8/8); sabotage 25 (85/85); LESSON 51; review answer
- 00:17 `7e958cc` ChatGPT review DboTvwWBLWT: 7/10 (same as prior) on Nov 6 AM recheck of 21:25 render
- 00:43 `2c07b96` regress.py: skip carousel templates (no reference reel; carousel-regress covers them), so a full run no longer crashes
- 01:06 `ef07fc7` Object reveals get object-like footage: rock/tree/breakout shots take a scenery photo when every video window is a person close-up; render gate also runs when the person turns up after the first frame; DboT auto-proof re-rendered (subject_layers 8/8); sabotage 26 (88/88); LESSON 52; response to ChatGPT 11-06 AM review
- 01:14 `8d2ead1` One-person reveals trace one person (keep_main: the user's people trimmed to the original subject's piece count); DboT auto-proof re-rendered (subject_layers 8/8); sabotage 90/90; LESSON 53
- 01:15 `04a32e4` DboT 11-06 AM response: name the final render's time
- 08:03 `2de4975` ChatGPT review DboTvwWBLWT: 7.5/10 (+0.5) on Nov 6 06:54 render
- 10:17 `60da4f6` ChatGPT review DboTvwWBLWT: 7.5/10 (up from 7/10) on Nov 6 AM scenery-photo render
- 12:08 `0b78ebf` Add branch warehouse: README.md
- 12:08 `178f303` Add branch warehouse: warehouse.py
- 12:08 `a2f0391` Add branch warehouse: index.html
- 12:09 `ca3f809` Make main landing page the Claude and ChatGPT warehouse
- 12:09 `06c2a55` Preserve main Creator before warehouse landing
- 12:09 `c5c0fb2` Make main landing page the Claude and ChatGPT warehouse
- 12:09 `edf2712` Preserve main Creator before warehouse landing
- 13:55 `4d5a341` Add isolated media HTTP regression tests for ranges and disconnects
- 13:55 `324bcea` Fix video range responses and tolerate cancelled browser previews
- 14:17 `57ded2e` Add five interactive dual-timeline editor concepts with local trim previews
- 14:31 `83270bb` Checkpoint Trim First implementation and remaining integration verification
- 14:31 `5dbf767` Test exact trim ranges and concurrent edit conflict detection
- 14:31 `fbacc4d` Add Trim First Editor pill preserving selected template
- 14:31 `ce6cb8f` Build Trim First editor with real media and paired timelines
- 14:39 `3ba7568` Verify real upload trim persistence and rendered source frames in isolation
- 17:40 `9411d8a` Test render action with incomplete timeline preserving manual trims
- 17:40 `7164350` Explain missing scenes and enable explicit fill-and-render action
- 18:11 `92c676c` Add phone-first per-clip editor with stacked comparison and swipe trimming
- 18:12 `45f066e` Add Phone Editor pill carrying the current reel template
- 18:23 `efdf787` Prepare browser-compatible AAC previews while preserving camera originals
- 18:23 `397b53a` Fix phone viewport and add independent clip and reference audio previews
- 18:34 `ac1f5f3` Record 24-hour cloud work brief for playback timeline editing and performance
- 18:41 `f04af9e` Reset cloud work deadline to a fresh 48-hour window
- 18:42 `9e68ea3` Start 48-hour cloud progress log
- 18:44 `42c6946` Test Sony PCM browser preview conversion
- 18:44 `a467745` Add automatic browser preview transcoder
- 18:45 `ca5c5e9` Record automatic preview implementation and tests
- 18:45 `92dc3b7` Generate browser previews automatically on upload
- 18:47 `4b3d497` Record verified PCM upload and render workflow
- 18:47 `53bee2d` Test PCM upload trim range and rendered audio
- 18:47 `b0ab363` Handle PCM audio during reel analysis
- 18:47 `6540176` Transcode incompatible source audio to AAC
- 18:48 `f032871` Record refreshed 48-hour work window
- 18:48 `ecff254` Refresh 48-hour development window
- 18:51 `c143cab` Record verified iPhone editor playback fixes
- 18:51 `409bfcb` Allow direct browser preview test execution
- 18:51 `08c59b1` Test phone playback cancellation seeking and audio
- 18:51 `a84a07e` Stabilize iPhone playback seeking audio and viewport
- 18:55 `371ca16` Test server retrim render guard
- 18:55 `0ce38c3` Test duration-preserving scene deletion
- 18:55 `fda97d4` Reject unretrimmed extended scenes server-side
- 18:55 `baf7867` Add duration-preserving scene deletion and undo
- 18:56 `684ef86` Record verified scene deletion and undo

### 2026-11-07 (7 commits)

- 23:46 `077b91e` Reconcile refreshed work window in progress log
- 23:46 `2a22c4a` Fix duplicated deadline text in cloud brief
- 23:48 `7f86913` Add ChatGPT 48-hour edit rundown
- 23:52 `9ded3a4` Document mixed-orientation iPhone render fix
- 23:52 `05e7467` Test mixed-orientation blurred video rendering
- 23:52 `94785da` Respect phone display rotation during decoding
- 23:52 `d3b23ac` Render mixed-orientation clips with blurred fill

### 2026-11-09 (5 commits)

- 19:58 `7952ec2` DboT 11-06 AM review: reframed photo subjects (whole-person boxes for layered reveals, person measured in the shown crop, traceable + assignment), silhouettes keep their shape, look gap for object reveals; auto-proof re-rendered (18.53 s standing man); sabotage 27 (99/99); LESSON 54; response
- 20:17 `648b748` DboT 10.27 s: object reveals match the original shot's colour (media cache v8 Lab per sample, OBJECT_HUE_GAP, nearest-colour scenery photo), no photo shown twice within 3 s; auto-proofs re-rendered (DboT/De_Aq/DfBga all PASS); sabotage 28 (103/103); LESSON 55
- 20:40 `f8d33c1` Cut-out windows matched by person area, not only box (media cache v9 parea, AREA_W); plan re-runs for person reveals that lost their window; DboT 13.67 s trace 0.44 vs 0.33 (was 0.77); auto-proofs re-rendered all PASS; sabotage 29 (107/107); LESSON 56
- 20:53 `ff84a1f` Layered reveals pass the render's band gate in the planner (auto.band_gate, re-plan to a reframed photo); DboT 11.60 s breakout is his traced hiker photo, not the original's silhouette cut from a car interior; auto-proof re-rendered all PASS; regress PASS; sabotage 30 (110/110); LESSON 57
- 21:17 `4b92b87` Object reveals trace the user's own object (persons.thing_mask, segment.own_object, mode "object"); original outline is the fallback, smoothed only when ragged (clean_shape); DboT 10.27/17.77 s his bison, 15.63 s smooth tree; auto-proof 13/13 PASS, transitions 8/8; regress PASS; sabotage 31 (113/113); LESSON 58

### 2026-11-10 (6 commits)

- 07:04 `896757f` Object reveals: thing_mask drops surroundings cut by >= 2 frame edges (car cabin, hands+ticket on Daxton's clips); auto.object_gate replays the render's object decision, scenery_photo prefers photos with their own object (+0.3, under one reuse); DboT fills unchanged 13/13 PASS; regress PASS; sabotage 32 (115/115); LESSON 59
- 09:41 `d85ce34` Phone media upright: frames.probe reports displayed size (rotation flag), render/cards apply EXIF orientation; cutouts_trace_person checked at the tracer's 540 px (failed a good 7.37 s matte, skipped #6/#10), IoUs in report; DboT auto on rc-examples/media 13/13 PASS (was 12/13); regress PASS; sabotage 33 (116/116); LESSON 60
- 09:42 `3761281` LESSON 60: 13 of 27 photos are EXIF-rotated (count fix)
- 11:46 `f22a6c9` De_Aq + DfBga auto on rc-examples/media (phone media): De_Aq 13/13, DfBga 12/12 self-checks PASS; proofs auto-proof/<id>_rc_examples, ALL VIDEOS NEWEST updated; run 30 log
- 13:56 `337a3be` CLI refuses a Python with OpenCV 5 and re-runs under setup_env.sh's (pinned venv-rc16 segfaulted); DfBga auto from venv-rc16 12/12 PASS; sabotage 34 (117/117); LESSON 61
- 14:53 `b2fb9d7` Reframed person reveals span the original's height (auto.reframes ranks by box x height match) and band_gate replays the render check on every reveal frame; DboT 11.60 s head 0.44->0.37, breakout IoU 0.25->0.40; auto 13/13 user_clips + rc-examples; regress PASS; sabotage 35 (120/120); LESSON 62

### 2026-11-12 (6 commits)

- 14:44 `3cba6a1` Merge origin/chatgpt into claude: trim editor, phone editor, Sony PCM previews, scene delete/undo, editing-skill switches
- 15:07 `5f3a46e` Hook library: word hooks (42 starter lines, 9 styles) + video hooks (every template's opening measured); auto --hook / --hook-video; hook_drawn / hook_readable / hook_joined checks; test_hooks 28/28; LESSON 63
- 18:52 `374af76` CLOUD_LOG: re-verified the chatgpt merge on De_Aq (13/13) and DfBga (12/12) auto + regress DboT PASS; DfBga unchanged on the hook commit
- 19:18 `132f29c` Add portfolio handoff package: diagram, interactive site, how-to guide, test report, changelog, AI log, reflection
- 19:20 `3cd4463` Add 68 s captioned demo video built from a real screen recording
- 19:22 `5807c07` Portfolio loop 1: verify setup_env.sh on a fresh copy, real rendering-progress frame, accurate platform note

### 2026-11-15 (1 commits)

- 15:26 `1a3b902` envguard: CLI, regress.py and every cv2-loading test re-exec off OpenCV 5 (venv-rc16 segfaulted in test_simple_page); sabotage 36 (121/121); LESSON 64

### 2026-11-16 (10 commits)

- 10:58 `96b6ed0` Merge origin/claude (envguard, re-verified merge) into claude; CLOUD_LOG keeps both sessions' runs
- 10:58 `6f9624f` Intake command (new reels -> templates + hooks), hook API (GET /api/hooks, POST /api/t/<id>/hook, video hook joined on Render), hook lines kept out of caption words
- 11:12 `e33ead3` start.sh: one command to pull the claude branch, set up Python, and serve Reel Copier on this computer (port 8616)
- 11:39 `bbeee62` Merge remote-tracking branch 'origin/claude' into claude
- 11:39 `c27c653` Simple page (/quick): Hook step (library line or own line, optional video opening), saved via /api/t/<id>/hook; test_simple_page 21/21, test_simple_browser 13/13
- 11:42 `e53969e` UI: open internal links in the same tab (no target=_blank) so browser Back works
- 11:45 `918f15d` Merge remote-tracking branch 'origin/claude' into claude
- 11:45 `402a21c` UI 3 (full editor): Hook section (library line / own line / opening), same /api/t/<id>/hook as /quick; hook rows kept out of the Words table; test_ui3_hook 12/12
- 11:57 `db125a0` CLAUDE.md / AGENTS.md: always push finished work (claude / chatgpt) so the Mac's auto-synced copy at 127.0.0.1:8616 gets it
- 12:10 `e4b187f` Mac support: RC_ALL_VIDEOS_DIR lets the Mac's auto-synced clone file renders outside git (keeps pulls unblocked); font list also searches ~/Library/Fonts and /Library/Fonts

### 2026-11-25 (6 commits)

- 11:44 `6cdbf03` Quick page: clip tray pinned above the shots, drag clips onto shots (mouse + touch hold), drag shot onto shot to swap (Swap buttons removed), OpenCut-style timeline (ruler, playhead, Text / Original / Your clips / Audio waveform tracks, zoom); uploads 3 at a time, streamed to disk, browser preview made in the background
- 11:52 `55d9f2c` Quick page tests: drag shot->shot swap, tray->shot, timeline blocks + waveform + click-to-seek, phone touch hold-and-drag (test_simple_browser 18/18); PCM preview test waits for the background preview; phone timeline footer + smaller player
- 11:56 `264aaec` Uploads: the tray tile's still is made right after the upload (ready by the time the page asks), thumbnails written aside then renamed so concurrent requests never clash
- 12:03 `af6ffc6` Each uploaded clip is scanned once in the background right after the upload (media.prescan) and cached; a drop on a shot (fit_one) and Auto-assign read the cache
- 12:05 `2160e55` HOW_IT_WORKS.md: plain-language tour of the code (copy a reel -> template, fill, render, checks, app, upload path, Quick fill page, every module); CLAUDE.md: project overview so every session starts knowing the project
- 12:10 `8013dba` Quick page: a shot whose clip file is gone shows 'file missing, drop a clip here' instead of a broken image

### 2026-11-29 (13 commits)

- 12:36 `ea5bc14` Merge claude into main and retire the warehouse launcher
- 12:36 `2423d7d` Ignore generated clip previews and record every branch
- 12:37 `4739f45` Link the main sync pull request from BRANCHES.md
- 12:45 `c6eba8e` Let the iPhone reach the app only when asked, with a password.
- 19:18 `2f1ac9c` Add archive/README.md for the retired branches
- 19:18 `100775c` Archive claude-loop (dc0ecd79ec92) under archive/claude-loop
- 19:18 `68b86e1` Archive claude-merged-main (adad9ceb8349) under archive/claude-merged-main
- 19:18 `a063636` Archive ui3-creator (94c354a337f3) under archive/ui3-creator
- 19:18 `e4d454b` Archive cloud-1 (7fa6ece398a2) under archive/cloud-1
- 19:18 `842b7e7` Archive cloud-snapshot (8c7b71c7068b) under archive/cloud-snapshot
- 19:18 `ed65f3c` Archive master (59cd4d05e873) under archive/master
- 19:20 `4b07ee6` Record the retired branches on Archive
- 19:34 `ae8e38f` Harden phone mode and make Quick fill installable on the iPhone.

### 2026-12-01 (1 commits)

- 14:30 `6c23b4d` Canvas templates: your clips keep their own shape instead of being cut to the original's square box

### 2026-12-03 (1 commits)

- 09:41 `b238283` Merge pull request #5 from daxtontessmer-ai/cursor/phone-remote-access-e126

### 2026-12-04 (97 commits)

- 00:22 `e1bbc54` Bring the handoff package (portfolio/ from claude-sharp-ramanujan-lwrnzy @ 5807c07) into this branch, unchanged
- 00:29 `0d0023c` Auto-make: find the template's own fonts when laying out words (crashed on a computer without Caladea / InterDisplay installed)
- 00:29 `3f3c35a` iter 000: baseline on claude b238283 (fidelity 2.26; Auto-make crashes on a fresh machine: template fonts not found)
- 00:37 `910f498` iter 000: baseline benchmark on b238283 (fidelity 5.96, judge 4/10)
- 00:37 `a7e9c4d` Bring the handoff package (portfolio/) from claude-sharp-ramanujan-lwrnzy @ 5807c07 into this branch
- 00:38 `3793394` Words: more words than the caption's word boxes are split into its rows (balanced like the original) instead of dropping the extra words
- 00:39 `f91523c` iter 001: find the template's own fonts before laying out words (fidelity 2.26 -> 8.19)
- 00:44 `1720eab` iter 001 results: shot colour matching (fidelity 5.96 -> 6.76)
- 00:44 `096b232` iter 001: give each of your shots part of the original shot's light and colour (match_shots grade)
- 00:49 `6512a95` iter 002: extra typed words go into the caption rows instead of being dropped (fidelity 8.19 -> 8.27)
- 00:49 `fcfbbbb` iter 002 results: steady per-shot grade, reverted (fidelity 6.76 -> 6.65)
- 00:49 `5f7f1e4` Revert iter 002 (steady per-shot grade): fidelity 6.76 -> 6.65
- 00:49 `0ad7a6d` iter 002: one grade per shot (measured once on a small copy) and a gentler contrast lift
- 00:49 `52795c5` Render: each of your clips is pulled toward its shot's light and colour in the original (60% of the lightness gap as a gamma curve, 40% of the tint, inside the footage only)
- 00:50 `92a5cc2` iter 003: Auto-assign prefers clips with people where the original shot has people, and empty scenery where it has none
- 00:56 `2cb3ef6` iter 003 results: people-matched clip choice (fidelity 6.76 -> 7.07)
- 00:57 `c834ab5` iter 004: Auto-assign prefers clip windows with the original shot's light layout (bright top / dark bottom etc.)
- 00:58 `1ec2347` iter 003: pull each clip toward its original shot's light and colour (fidelity 8.27 -> 8.44)
- 00:58 `bee7ac7` Render: crop edges rounded to the nearest pixel (DeDAu's 1080 px box was cut as 1079 px and stretched, so every original frame came out soft)
- 01:03 `bc7de8a` iter 005: Auto-assign prefers clip windows already near the original shot's colour cast
- 01:03 `4bdc8ea` iter 004 results: light-layout match (fidelity 7.07 -> 7.31)
- 01:07 `d77c538` iter 004: note the frame strip
- 01:07 `63a29fa` iter 004: crop edges rounded to the nearest pixel (fidelity 8.44 -> 8.54)
- 01:08 `7f3d217` render: colour step also pulls contrast halfway to the original shot and lands the planned lightness
- 01:09 `bf1123e` iter 005 results: colour-cast clip choice, reverted (fidelity 7.31 -> 7.05)
- 01:09 `c40a1cc` Revert iter 005 (colour-cast clip choice): fidelity 7.31 -> 7.05
- 01:11 `bfdeb2c` iter 006: measure each original shot's motion in the clip scan's own units instead of estimating it (the estimate ran 3-7x high)
- 01:16 `80f4f3f` iter 005: colour step also matches contrast (fidelity 8.54 -> 8.74)
- 01:17 `8b66086` render: colour step pulls lightness 80% and tint 55% of the way to the original shot
- 01:17 `16364c6` iter 005: notes say only what was checked
- 01:18 `90e346e` iter 006 results: measured shot motion (fidelity 7.31 -> 7.36); progress.html first build
- 01:19 `cb64dd0` iter 007: Auto-assign matches how much of the frame people fill (close-up stays close-up, wide stays wide)
- 01:25 `af1bea9` iter 007 results: person-size match, reverted (fidelity 7.36 -> 7.34)
- 01:25 `e36a369` Revert iter 007 (person-size match): fidelity 7.36 -> 7.34
- 01:26 `c889025` ui3: word hint lists the original's words in reading order, counts typed words live, and says extra words are spread over the caption's lines
- 01:26 `79b5045` iter 006: stronger colour pull (fidelity 8.74 -> 8.79); progress.html
- 01:26 `2443b75` iter 008: Auto-assign spreads shots over more of your clips (reuse penalty 0.04 -> 0.12 per earlier use)
- 01:32 `206a097` iter 008 results: reuse penalty, reverted (fidelity 7.36 -> 7.24)
- 01:32 `606e217` Revert iter 008 (higher reuse penalty): fidelity 7.36 -> 7.24
- 01:33 `9265c4a` iter 009: the shot shown in tilted panels gets a clip that stands out from the clip under it, so the panes stay visible
- 01:35 `79db45a` iter 009 fix: compute the panel contrast target in the base-slot loop (NameError in the first try)
- 01:35 `1f2e4fd` auto: each shot's motion target is halfway between its rank and its absolute level
- 01:35 `ba2a3c4` iter 007: editor word hint in reading order with live word count (fidelity 8.79 -> 8.79)
- 01:36 `49dec18` SCORING.md: two more honest limits (OCR noise on DdttsZCqYA5, still-photo motion)
- 01:42 `a6fad6b` iter 010: retry the higher clip-reuse penalty (0.04 -> 0.12) now that the panel transition is guarded
- 01:42 `3e600e5` iter 009 notes: correct the first-try commit hash
- 01:42 `b612da8` iter 009 results: panel contrast guard, same render as 006 (fidelity 7.36 -> 7.36)
- 01:43 `1a3e3d1` Revert "auto: each shot's motion target is halfway between its rank and its absolute level"
- 01:43 `03f4f90` iter 008 (reverted): motion target halfway between rank and absolute level (fidelity 8.79 -> 8.72)
- 01:49 `16f466b` iter 010 results: reuse penalty retry, reverted (fidelity 7.36 -> 7.24)
- 01:49 `9c22dde` Revert iter 010 (reuse penalty retry): fidelity 7.36 -> 7.24
- 01:50 `45f951b` iter 011: smooth slow motion: blend neighbouring clip frames in the slow part of a speed ramp instead of repeating them
- 01:57 `8e67f0b` iter 012: stronger shot colour match (70 % -> 85 % of the way to the original shot's look)
- 01:57 `f899733` iter 011 results: smooth slow motion (fidelity 7.36 -> 7.37)
- 02:04 `3caab5c` iter 013: a photo shot filled from a video holds one sharp frame as a still, like the original's photo
- 02:04 `0c2b1b5` iter 012 results: stronger colour match (fidelity 7.37 -> 7.53); progress.html refresh
- 02:11 `a6c5221` iter 014: light-layout match uses a 3x3 grid (left / centre / right too), not just three rows
- 02:11 `68e93d0` iter 013 results: photo shots held still (fidelity 7.53 -> 7.91)
- 02:18 `5f45033` iter 015: Auto-assign weighs matching the original shot's motion more (0.45 -> 0.7)
- 02:18 `7f01da2` iter 014 results: 3x3 light layout, reverted (fidelity 7.91 -> 7.81)
- 02:18 `a7a1c34` Revert iter 014 (3x3 light layout): fidelity 7.91 -> 7.81
- 02:24 `223f56e` iter 015 results: motion weight, reverted (fidelity 7.91 -> 7.83)
- 02:24 `91a4520` Revert iter 015 (stronger motion weight): fidelity 7.91 -> 7.83
- 02:25 `721d8bf` iter 016: reframe a shot (crop to 85 %) so your person sits where the original's person does
- 02:32 `47abc54` iter 017: faster shot colour match (stats on every 4th pixel, change applied as a lookup table): 0.25 -> 0.014 s per frame
- 02:32 `98a4f10` iter 016 results: subject reframing (fidelity 7.91 -> 7.92)
- 02:37 `27c3568` iter 018: third try of the higher clip-reuse penalty (0.04 -> 0.12) on top of the still-photo and reframe changes
- 02:37 `528e61c` iter 017 results: faster colour match, render 345 -> 235 s (fidelity 7.92 -> 7.92)
- 02:42 `74a0428` iter 018 results: reuse penalty third try, reverted (fidelity 7.92 -> 7.68)
- 02:42 `93df01a` Revert iter 018 (reuse penalty, third try): fidelity 7.92 -> 7.68
- 02:43 `0757a97` iter 019: at the original's hard cuts, Auto-assign avoids a clip that looks like the shot before it
- 02:47 `10dad7e` iter 020: Auto-assign weighs the light layout match more (0.3 -> 0.5)
- 02:47 `f20ce9e` iter 019 results: hard-cut contrast, reverted (fidelity 7.92 -> 7.92)
- 02:47 `34fe737` Revert iter 019 (hard-cut contrast): fidelity 7.9224 -> 7.9219
- 02:52 `0be3462` iter 021: full shot colour match (85 % -> 100 % of the way to the original shot's look)
- 02:52 `73bf0c6` iter 020 results: light-layout weight, reverted (fidelity 7.92 -> 7.82)
- 02:52 `2b9ee7c` Revert iter 020 (stronger light-layout weight): fidelity 7.92 -> 7.82
- 02:57 `f203c5f` iter 022: Auto-assign weighs people / no people matching more (0.35 -> 0.6)
- 02:57 `aa04b89` iter 021 results: full colour match, reverted (fidelity 7.92 -> 7.84); progress.html refresh
- 02:57 `1e621aa` Revert iter 021 (full colour match): fidelity 7.92 -> 7.84
- 03:02 `48aecc7` iter 022 results: people weight, reverted (fidelity 7.92 -> 7.91)
- 03:02 `d51bfdf` Revert iter 022 (stronger people weight): fidelity 7.92 -> 7.91
- 03:11 `b2fbbf9` iter 023 + 024: final benchmark twice on the final code, both 7.92 (same video as 017)
- 03:18 `9eb1718` Before/after write-up, real app screenshots, progress page, changelog and handoff index for the Dec 4 run
- 11:58 `f6d5065` Remove the run date from the iteration docs, keep the clock times
- 12:52 `cdc16f6` Add DeDAuufgn2C before/after footage on user_clips for documentary
- 12:54 `75e17fc` Second reel before/after: DeDAuufgn2C with the same 11 clips, baseline b238283 vs final code (fidelity 4.59 -> 5.31)
- 14:02 `1bc26cc` Score DZ-InDltsgq on user_clips and match muted reels per shot
- 21:42 `7a95f91` Add project-handoff/: rubric-shaped package (guide PDF, infographic prompts and fact-check, text vs visual, changelog prompt, index)
- 22:06 `1b6597b` Handoff: build guide, test report and changelog into overview.html; HTML versions of the docs for the index
- 22:17 `c421d4d` Handoff: overview.html fully self-contained (progress table and chart, verify output, update prompt, how-it-copies built in)
- 22:27 `417d8f6` Handoff: Daxton's final reflection in his own words; tool log lists Codex as he named it
- 22:31 `8ba6e49` Handoff: Daxton's own text vs visual comparison, no open [DAXTON INPUT] markers left
- 22:31 `58bc9f1` Guide: Daxton's personal validation results; step 3 terminal note, step 5 optional, words known issue
- 22:37 `194e801` Handoff: screenshots gallery and evidence index pages
- 22:37 `46f66c8` Handoff: simple top level (index.html, showcase.mp4, guide.pdf, files/), videos on the index, gallery and evidence pages
- 22:43 `bb77a71` Handoff index: two videos (showcase + first-reel original/before/after)
