# 📋 receipt · EP.100 · 2026-11-29

| | |
|---|---|
| track | **halogen drizzle** (melodic_trap) |
| mode | publish · full |
| youtube | https://youtu.be/67jvKK9AOhI · short: https://youtu.be/6nr6Q1Bw2nw |
| multipost dial | `fb,tt,ig` |
| took | 987.7 s |
| run | https://github.com/holymusic1020/yt__songs_a_cong_collections_of_Public_songs_i_liked/actions/runs/46296357036 @ 5b434b5 |

## lanes

| lane | result |
|---|---|
| dsp | off — DSP_PACK=0 — streaming packs off |
| fb | published |
| fb_reel_id | 122129095107453777 |
| fb_video | published |
| fb_video_id | 30118340401082949 |
| ig | published (reel) |
| ig_media_id | 18123819823950947 |
| ig_photo | published |
| ig_photo_id | 18106580636039794 |
| ig_user | nixspeech |
| ig_video | off — set MULTIPOST_IG_LONG=1 to also post the long video to IG |
| tt | rejected 400: {"error":{"code":"invalid_params","message":"The chunk size is invalid","log_id":"202611300254345217836E700605CBE1FC"}} |

## 🩺 lane audit

MULTIPOST dial: `fb,tt,ig` · lanes wanted: `fb, tt, ig`

- 🟡 tt posts as SELF_ONLY (pre-approval law) → they land PRIVATE on the account (🔒 on the profile, invisible to everyone else). That is expected until TikTok approves the app, then flip repo var TIKTOK_PRIVACY=PUBLIC_TO_EVERYONE.
- 🟡 the read-only canary saw no checkpoint flag — but it CANNOT prove you are unblocked (run #100: clean canary, real post still rejected with code 368). Trust the fb lane result in this receipt, not this line.
