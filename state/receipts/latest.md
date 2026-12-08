# 📋 receipt · EP.106 · 2026-12-08

| | |
|---|---|
| track | **wet balcony tiles** (lastjuly) |
| mode | publish · full |
| youtube | https://youtu.be/JHetqEbQMHA · short: https://youtu.be/-NZjkzT_6mM |
| multipost dial | `fb,tt,ig` |
| took | 377.3 s |
| run | https://github.com/holymusic1020/yt__songs_a_cong_collections_of_Public_songs_i_liked/actions/runs/48169932352 @ 5507d0c |

## lanes

| lane | result |
|---|---|
| dsp | off — DSP_PACK=0 — streaming packs off |
| fb | published |
| fb_reel_id | 122130937329453777 |
| fb_video | published |
| fb_video_id | 1140709485538922 |
| ig | published (reel) |
| ig_media_id | 18140356969649499 |
| ig_photo | published |
| ig_photo_id | 18000846750028886 |
| ig_user | nixspeech |
| ig_video | off — set MULTIPOST_IG_LONG=1 to also post the long video to IG |
| tiktok_publish_id | v_pub_file~v2-1.7717054933832599573 |
| tt | uploaded → DRAFT (boss publishes in-app) |

## 🩺 lane audit

MULTIPOST dial: `fb,tt,ig` · lanes wanted: `fb, tt, ig`

- 🟡 tt posts as SELF_ONLY (pre-approval law) → they land PRIVATE on the account (🔒 on the profile, invisible to everyone else). That is expected until TikTok approves the app, then flip repo var TIKTOK_PRIVACY=PUBLIC_TO_EVERYONE.
- 🟡 the read-only canary saw no checkpoint flag — but it CANNOT prove you are unblocked (run #100: clean canary, real post still rejected with code 368). Trust the fb lane result in this receipt, not this line.
