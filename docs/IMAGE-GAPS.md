# Image-gap hunt + audit — meme atlas v6

Date: 2027-01-02 (Asia/Tehran). Scope: `repo/assets/` (105 files), `data/creatures.csv` (50 rows), `assets/IMAGE-PROVENANCE.md`, creature pages. Web hunt via browser.search/open only; **no image downloaded** — no new genuine source frame was found, so `v6/hunt/` stays empty.

## Headline counts (primary image in creatures.csv)

| Type | Count | Creatures |
|---|---:|---|
| Real source frame (A9YLE) | 43 | all except below |
| AI-parody / fan (ice-wall reel, not A9YLE) | 2 | بابا زليق, الزلاليقة |
| Ambiguous AI-parody | 1 | الدكش (frame shows the same green mustached ogre just named الحنكليس; no separate visual cut) |
| Missing (placeholder only) | 4 | الزربوطان, الهصلاص, أبو الزول, الأبخنوس |
| **Total** | **50** | |

Extras beyond primaries: 64 `real-*.jpg` total (incl. gallery `-2/-3` + `real-team-rahma.jpg` + `real-tournament-bracket.jpg`), 4 `fan-*.jpg` (العاعاعوط/الحافوزليق/الحنكليس/الشمقمق, from arbitersofmercy.online), 11 `placeholder-*.jpg` (4 still primary; 7 obsolete for creatures that now have real/parody frames: الدكش, بابا زليق, الزلاليقة, لاري, سبونجزليق, ستيفزليق, زعفور العظيم), 12 atlas-reconstruction PNG + 13 SVG (v1 secondary layer, not real).

Resolution: 44/50 primaries are 720px wide (mostly 720×706), 6 are 1080px (الدكش, بابا زليق, الزلاليقة 1080×940; لاري, سبونجزليق, ستيفزليق 1080×1080). So the whole A9YLE tournament set is uniformly low-res for print/large display — a systemic weakness, not per-creature. Smallest/most-compressed primaries: هيروبراين ظلام 15KB, كيف جيت المحبة 16KB, العصفور اندبندن 20KB (gallery `-2` only 720×406), السبعاتون/برايم فهد 21KB. No exact duplicate files (SHA-256 all distinct); placeholders are near-identical template by design (aHash distance 0–3/256). Only semantic duplicate: الدكش frame = الحنكليس character.

Provenance gaps to fix in v6: 6 real files are **not named** in IMAGE-PROVENANCE.md — `real-larry-2.jpg`, `real-steve-zliq-2.jpg`, `real-steve-zliq-3.jpg`, `real-zaafour-al-azim-2.jpg`, `real-team-rahma.jpg`, `real-tournament-bracket.jpg` (fan/placeholder/SVG/PNG are covered generically). Unreferenced in creatures/index/README: all 12 PNG reconstructions, 7 obsolete placeholders, `real-larry-2.jpg`, `real-steve-zliq-2/3.jpg` (gallery orphans — wire into creature pages or drop). Stale CSV statuses: سبونجزليق/زعفور/لاري still say unattested/no-image though real frames + provenance exist.

## Per-creature audit (50)

Counts = files in assets/ whose name contains the slug (real/fan/placeholder/reconstruction-PNG+SVG). Primary = creatures.csv `image`.

| # | Creature | Slug | Primary type | Primary (px, KB) | real | fan | placeholder | recon | Flags |
|---:|---|---|---|---|---:|---:|---:|---:|---|

| 1 | العاعاعوط | al-aaaut | real | real-al-aaaut.jpg (720×706, 36KB) | 2 | 1 | 0 | 2 |  |
| 2 | الحافوزليق | al-hafoozliq | real | real-al-hafoozliq.jpg (720×706, 35KB) | 3 | 1 | 0 | 2 |  |
| 3 | السكرتح | al-sakartah | real | real-al-sakartah.jpg (720×706, 44KB) | 2 | 0 | 0 | 2 | name-only attestation |
| 4 | الشمقمق | al-shamqamq | real | real-al-shamqamq.jpg (720×706, 27KB) | 2 | 1 | 0 | 2 |  |
| 5 | الجعبوق | al-jaabouq | real | real-al-jaabouq.jpg (720×706, 44KB) | 2 | 0 | 0 | 2 |  |
| 6 | الزربوطان | al-zarboutan | **MISSING** | placeholder-al-zarboutan.jpg (720×720, 41KB) | 0 | 0 | 1 | 2 | no real image; exact spelling unattested |
| 7 | الهصلاص | al-haslas | **MISSING** | placeholder-al-haslas.jpg (720×720, 40KB) | 0 | 0 | 1 | 2 | no real image; exact spelling unattested |
| 8 | الحنكليس | al-hankalis | real | real-al-hankalis.jpg (720×706, 41KB) | 2 | 1 | 0 | 2 |  |
| 9 | الدكش | al-daksh | ambiguous AI-parody | real-al-daksh.jpg (1080×940, 21KB) | 1 | 0 | 1 | 1 | visual = الحنكليس ogre; identity unresolved; very small file |
| 10 | بابا زليق | baba-zaliq | AI-parody | real-baba-zaliq.jpg (1080×940, 34KB) | 1 | 0 | 1 | 2 | single-source parody; not A9YLE canon |
| 11 | حمبوله | hamboula | real | real-hamboula.jpg (720×706, 29KB) | 2 | 0 | 0 | 2 |  |
| 12 | السبعاتون | al-sabaatoun | real | real-al-sabaatoun.jpg (720×706, 21KB) | 1 | 0 | 0 | 2 | name-only, single witness; single frame only; very small file |
| 13 | السنفور القط | al-sanfour-al-qit | real | real-al-sanfour-al-qit.jpg (720×706, 50KB) | 1 | 0 | 0 | 2 | single frame only |
| 14 | أبو حسيبة | abu-hasiba | real | real-abu-hasiba.jpg (720×706, 28KB) | 2 | 0 | 0 | 0 |  |
| 15 | عانتيل | antil | real | real-antil.jpg (720×706, 30KB) | 1 | 0 | 0 | 0 | single frame only |
| 16 | عباس دي واترسون | abbas-di-watterson | real | real-abbas-di-watterson.jpg (720×706, 40KB) | 1 | 0 | 0 | 0 | single frame only |
| 17 | علي المرياني | ali-al-miryani | real | real-ali-al-miryani.jpg (720×706, 31KB) | 1 | 0 | 0 | 0 | single frame only |
| 18 | الكريستيانوزليق | al-cristiano-zliq | real | real-al-cristiano-zliq.jpg (720×706, 43KB) | 1 | 0 | 0 | 0 | single frame only |
| 19 | الأرنب المغرز | al-arnab-al-mughraz | real | real-al-arnab-al-mughraz.jpg (720×706, 29KB) | 1 | 0 | 0 | 0 | single frame only |
| 20 | البوزكلون | al-bouzakloun | real | real-al-bouzakloun.jpg (720×706, 35KB) | 1 | 0 | 0 | 0 | single frame only |
| 21 | الميسيزليق | al-messi-zliq | real | real-al-messi-zliq.jpg (720×706, 30KB) | 1 | 0 | 0 | 0 | single frame only |
| 22 | الموسيقار | al-mousiqar | real | real-al-mousiqar.jpg (720×706, 34KB) | 1 | 0 | 0 | 0 | single frame only |
| 23 | حلاق الرحمة | hallaq-al-rahma | real | real-hallaq-al-rahma.jpg (720×706, 34KB) | 2 | 0 | 0 | 0 |  |
| 24 | نيمارزليق | neymar-zliq | real | real-neymar-zliq.jpg (720×706, 41KB) | 2 | 0 | 0 | 0 |  |
| 25 | القطليس | al-qatlis | real | real-al-qatlis.jpg (720×706, 30KB) | 1 | 0 | 0 | 0 | single frame only |
| 26 | الولوال | al-walwal | real | real-al-walwal.jpg (720×706, 27KB) | 1 | 0 | 0 | 0 | single frame only |
| 27 | البنزيموزليق | al-benzima-zliq | real | real-al-benzima-zliq.jpg (720×706, 26KB) | 1 | 0 | 0 | 0 | single frame only |
| 28 | تومزليق | tom-zliq | real | real-tom-zliq.jpg (720×706, 36KB) | 1 | 0 | 0 | 0 | single frame only |
| 29 | الجمل أبو رأسين | al-jamal-abu-rasain | real | real-al-jamal-abu-rasain.jpg (720×706, 43KB) | 1 | 0 | 0 | 0 | single frame only |
| 30 | راموسزليق | ramos-zliq | real | real-ramos-zliq.jpg (720×706, 56KB) | 1 | 0 | 0 | 0 | single frame only |
| 31 | برايم فهد | prime-fahd | real | real-prime-fahd.jpg (720×706, 21KB) | 1 | 0 | 0 | 0 | single frame only; very small file |
| 32 | العصفور اندبندن | al-asfour-andabdan | real | real-al-asfour-andabdan.jpg (720×706, 20KB) | 2 | 0 | 0 | 0 | very small file |
| 33 | بيبيزليق | baby-zliq | real | real-baby-zliq.jpg (720×1256, 29KB) | 1 | 0 | 0 | 0 | identity uncertain per CSV status; single frame only |
| 34 | هيروبراين ظلام | herobrine-zalam | real | real-herobrine-zalam.jpg (720×706, 15KB) | 1 | 0 | 0 | 0 | single frame only; very small file |
| 35 | سبيد الرحمة | speed-al-rahma | real | real-speed-al-rahma.jpg (720×706, 35KB) | 1 | 0 | 0 | 0 | identity guessed per CSV; single frame only |
| 36 | الحانكتور | al-hanktour | real | real-al-hanktour.jpg (720×706, 42KB) | 1 | 0 | 0 | 0 | single frame only |
| 37 | أبو شوقي | abu-shawqi | real | real-abu-shawqi.jpg (720×706, 35KB) | 1 | 0 | 0 | 0 | form unstable across reels; single frame only |
| 38 | بندر الرحمة | bandar-al-rahma | real | real-bandar-al-rahma.jpg (720×706, 29KB) | 1 | 0 | 0 | 0 | single frame only |
| 39 | الديموغرافي | al-demographic | real | real-al-demographic.jpg (720×706, 38KB) | 1 | 0 | 0 | 0 | name spelling unstable; single frame only |
| 40 | ريكاردو ميلوس | ricardo-milos | real | real-ricardo-milos.jpg (720×706, 26KB) | 1 | 0 | 0 | 0 | single frame only |
| 41 | فلوبا | floppa | real | real-floppa.jpg (720×706, 29KB) | 1 | 0 | 0 | 0 | single frame only |
| 42 | كيف جيت المحبة | kaif-jit-al-mahaba | real | real-kaif-jit-al-mahaba.jpg (720×706, 16KB) | 1 | 0 | 0 | 0 | single frame only; very small file |
| 43 | زيزوار | zizwar | real | real-zizwar.jpg (720×806, 34KB) | 1 | 0 | 0 | 0 | identity unclear per CSV; single frame only |
| 44 | ستيفزليق | steve-zliq | real | real-steve-zliq.jpg (1080×1080, 78KB) | 3 | 0 | 1 | 0 |  |
| 45 | زعفور العظيم | zaafour-al-azim | real | real-zaafour-al-azim.jpg (720×720, 62KB) | 2 | 0 | 1 | 0 | CSV status says no atlas image but real frame exists — stale |
| 46 | لاري | larry | real | real-larry.jpg (1080×1080, 48KB) | 2 | 0 | 1 | 0 | CSV status says no atlas image but real frame exists — stale |
| 47 | أبو الزول | abu-al-zoul | **MISSING** | placeholder-abu-al-zoul.jpg (720×720, 40KB) | 0 | 0 | 1 | 0 | name-only in Mo3jam gang list |
| 48 | الأبخنوس | al-abkhanous | **MISSING** | placeholder-al-abkhanous.jpg (720×720, 40KB) | 0 | 0 | 1 | 0 | name-only in Mo3jam gang list |
| 49 | سبونجزليق | sponge-zliq | real | real-sponge-zliq.jpg (1080×1080, 127KB) | 1 | 0 | 1 | 0 | CSV status still says unattested but provenance says 2026 frame refutes it — stale status; single frame only |
| 50 | الزلاليقة | al-zalaliqa | AI-parody | real-al-zalaliqa.jpg (1080×940, 43KB) | 1 | 0 | 1 | 0 | single-source parody; not A9YLE canon |

## Web hunt — 4 imageless + 3 weak (2027-01-02)

Queries run (Arabic variants + A9YLE/عالم الرحمة/ما وراء الجدار الجليدي, quoted and unquoted, site:youtube/tiktok, transliteration): الزربوطان/الزريوطان, الهصلاص/الهلاص, أبو الزول/ابو الزول, الأبخنوس/الابخنوس, بابا زليق, الزلاليقة/الزلالقة, الدكش/الدوكش, العصابة الأصلية list, لعبة أحلام العصر characters, arbitersofmercy.

### Verdict: no new genuine image for any of the 7. Confidence high that none is publicly indexed.

| Creature | Best lead (exact URL) | What it actually shows | Confidence it yields a real image |
|---|---|---|---|
| الزربوطان (الزريوطان) | https://en.mo3jam.com/home?dialect=ALL&order=popular&page=1642 (Mo3jam شمقمق entry, opened & verified) | Text only: gang list; الزريوطان = lives in cities near internet, runs online fraud. No image, no description of form. Exact form الزربوطان: zero hits. | None found; ~90% no public image exists |
| الهصلاص (الهلاص) | same Mo3jam URL | Name only in gang list, zero description. الهصلاص exact: zero relevant hits. | None; ~92% |
| أبو الزول | same Mo3jam URL | Name only. Other hits are unrelated (أبو زقول, الزولي scholars). | None; ~92% |
| الأبخنوس | same Mo3jam URL | Name only — the single indexed source for all four. | None; ~92% |
| بابا زليق | https://www.instagram.com/reel/DJ1ee1wJSW1/ (@3attarx MohamedElattar, 2025-05-19) | The known AI-parody ice-wall reel; already the source of current frame. No second source indexed. | Already have best frame; no upgrade found |
| الزلاليقة (الزلالقة) | same reel | Same; subtitle spelling الزلالقة. No other source. | Same |
| الدكش (الدوكش) | same reel | Narration names الدوكش over الحنكليس-like ogre; search confirms no separate depiction. Prime Fahd page also notes a possible الدكرج/الدكش reading in tournament round 2 — worth a frame-check of that announcement segment, unindexed by text search. | Low (~15%) via round-2 bracket/announcement re-watch |

Negative evidence worth recording: A9YLE YouTube catalogue descriptions (بطولة الرحمة الكونية PLnoEcLRjN0 chapter list, إنمي الرحمة S2/S3, shorts) enumerate fighters and never name the four; arbitersofmercy.online (opened) has only الحافوزليق/شمقمق/العاعاعوط fan images; لعبة أحلام العصر promo reels show known roster only. TikTok site-search returned only unrelated religious content. This matches v3's full-catalogue sweep conclusion in IMAGE-PROVENANCE.md.

### Remaining leads (need live browser / in-app search, not text search)
1. Instagram/TikTok in-app search: #عالم_الرحمة, #انمي_الرحمة, الزريوطان, الهلاص — fan art may exist unindexed. Any find = fan layer, label as such, never "real".
2. A9YLE Discord (invite in video descriptions) — character-request threads may depict the four.
3. Fever Dreams Game itself (Google Play `com.a9yle.com.feverdreams.game`) — roster/sprites may include gang members; screenshots would be genuine source frames with provenance if present.
4. Re-watch tournament round-2 announcement for الدكرج/الدكش reading (prime-fahd.md note).

## v6 recommendations
1. Keep 4 placeholders; do **not** substitute AI/fan images as real. Optionally commission clearly-labelled fan reconstructions as secondary layer (like existing SVG/PNG for الزربوطان/الهصلاص; أبو الزول/الأبخنوس lack even that).
2. Rename/relabel الدكش primary as ambiguous in UI (already in caption); consider placeholder-primary + parody frame in gallery to avoid implying a distinct creature portrait.
3. Add provenance rows for the 6 unnamed real files; wire or remove orphan gallery frames; delete or archive 7 obsolete placeholders; fix 3 stale CSV statuses.
4. Upscale path: re-extract A9YLE frames at source max (720 is likely source-capped; verify one video's max res before promising HD).
