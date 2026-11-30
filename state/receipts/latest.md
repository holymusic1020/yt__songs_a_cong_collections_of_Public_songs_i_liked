# 📋 receipt · EP.101 · 2026-11-30

| | |
|---|---|
| track | **humid overpass static** (summer_rap) |
| mode | publish · short |
| youtube | — · short: https://youtu.be/ThdozV72chk |
| multipost dial | `fb,tt,ig` |
| took | 1836.2 s |
| run | https://github.com/holymusic1020/yt__songs_a_cong_collections_of_Public_songs_i_liked/actions/runs/46535059703 @ 8699c80 |

## lanes

| lane | result |
|---|---|
| dsp | off — DSP_PACK=0 — streaming packs off |
| fb | published |
| fb_reel_id | 122129284791453777 |
| ig | published (reel) |
| ig_media_id | 18342829543274007 |
| ig_photo | published |
| ig_photo_id | 18116219447234161 |
| ig_user | nixspeech |
| tiktok_publish_id | v_pub_file~v2-1.7714111167714871317 |
| tt | uploaded → DRAFT (boss publishes in-app) |

## 🩺 lane audit

MULTIPOST dial: `fb,tt,ig` · lanes wanted: `fb, tt, ig`

- 🟡 tt posts as SELF_ONLY (pre-approval law) → they land PRIVATE on the account (🔒 on the profile, invisible to everyone else). That is expected until TikTok approves the app, then flip repo var TIKTOK_PRIVACY=PUBLIC_TO_EVERYONE.
- 🟡 the read-only canary saw no checkpoint flag — but it CANNOT prove you are unblocked (run #100: clean canary, real post still rejected with code 368). Trust the fb lane result in this receipt, not this line.
