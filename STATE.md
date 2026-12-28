# apk-factory — STATE

GitHub Pages / PWA URL → signed WebView APK (GitHub Actions). Files: `.github/workflows/build-apk.yml`, `config.json`, `keystore.jks`.

## Version history
- **2026-12-28 — ANVDaily: roz tay samay par notification** (उधार खाता ke liye, sab apps me available, opt-in): page `ANVDaily.set(on, hour, minute, count, title, body, url)` deta hai; `DailyAlarm` receiver roz us samay (exact alarm jahan allowed; app band ho tab bhi; restart/update ke baad wapas) notification dikhata hai (count 0 ho to nahi). Dabane par `url` (intent:// — package na ho to browser_fallback_url — ya https), warna app; buttons "💬 WhatsApp" + "📒 Open app". `testNow()`, `next()`. Android 13+ par POST_NOTIFICATIONS chahiye (page ANVAlert.requestNotif se maangta hai).
- **2026-12-28 — ANVShare.image(dataUrl, name, phone, pkg, text)** (उधार खाता picture receipt ke liye, sab apps me available, opt-in): page ki banayi picture (PNG/JPEG/PDF data URL) app ke cache `anvshare/` me likhi jaati hai aur apne `ShareProvider` (content://<package>.anvshare/<file>, sirf padhna, sirf is folder se, koi androidx nahi) se ACTION_SEND hota hai, caption EXTRA_TEXT. `phone` (91…) diya ho to `jid` extra → WhatsApp aksar seedha usi chat me khulta hai; `pkg` (com.whatsapp / com.whatsapp.w4b) phone me ho to wahi app, warna chooser. Return "ok" / "chooser" / "err". 1 din purani files apne-aap hatti hain. Build 68 (उधार खाता v2.0.9) safal.
- **2026-12-24 — ANVApps.has(pkg)** (उधार खाता ke liye): page pooch sakta hai phone me WhatsApp (`com.whatsapp`) / WhatsApp Business (`com.whatsapp.w4b`) hai ya nahi. Android 11+ ke liye manifest me `<queries>` sirf in do package ke liye; doosre package ke liye `<queries>` badhana padega.
- **2026-12-24 — onAnvResume / onAnvPause**: app wapas aane par `window.onAnvResume()` aur jaane par `window.onAnvPause()` (page ne banaya ho tabhi) — उधार खाता me ek-ek karke WhatsApp reminder ke liye.
- **2026-12-24 — ANVBackup: raat 12 baje auto backup** (उधार खाता ke liye, sab apps me available, opt-in): page `ANVBackup.store(folder, prefix, keep, json)` se apna backup deta hai (app ki internal file me rakha jaata hai). `BackupAlarm` receiver har raat 12:00 (AlarmManager exact jahan allowed, warna inexact; app band ho tab bhi) use `Download/<folder>/<prefix>-YYYY-MM-DD.json` (MediaStore, Android 10+; purane me WRITE permission se) me likhta hai aur sirf aakhri `keep` files rakhta hai. Phone restart / app update ke baad alarm wapas (BOOT_COMPLETED, MY_PACKAGE_REPLACED). Aur: `saveNow()` (abhi file), `off()`, `last()`, `lastFile()`, `error()`. Permissions: RECEIVE_BOOT_COMPLETED, SCHEDULE_EXACT_ALARM (≤32), USE_EXACT_ALARM. Page store na kare to kuch nahi hota.
- **2026-12-24 — Maskable icon support**: manifest me `purpose: maskable` wala PNG icon ho to wahi liya jaata hai aur Android adaptive icon ka foreground poora (100%) bharta hai, launcher khud gol/squircle kaatta hai. Maskable na ho to pehle jaisa (60% beech me). Doosre apps par koi asar nahi.
- **2026-12-24 — ANVContacts bridge** (उधार खाता ke liye, sab apps me available): `ANVContacts.pick()` phone ki contact list (ACTION_PICK, Phone.CONTENT_URI) kholta hai; chuna hua naam + number `window.onAnvContact({name,phone}, null)` se page ko milta hai (cancel → `(null,'cancel')`). READ_CONTACTS permission nahi chahiye (picker sirf chuna hua contact deta hai). WebView me web Contact Picker API nahi chalti, isliye ye bridge.
- **2026-11-26 — MODIFY_AUDIO_SETTINGS add**: WebView me getUserMedia mic ke liye RECORD_AUDIO ke saath ye bhi zaroori hai, warna "NotReadableError: Could not start audio source" (VOICE RATE me "माइक नहीं खुला"). Normal permission hai, popup nahi aata.
- **2026-11-26 — Mic runtime permission fix** (VOICE RATE ke liye, sab apps me): web page `getUserMedia` se mic/camera maange to APK pehle Android runtime permission (RECORD_AUDIO / CAMERA) maangta hai, phir WebView ko grant karta hai. Pehle sirf WebView grant hota tha, Android permission kabhi nahi maangi jaati thi → mic "NotAllowed". Mana karne par toast.
- **2026-10-18 — intent:// links fix**: `intent://…#Intent;package=…;end` ab `Intent.parseUri` se khulta hai (doosra app jaise MT5 kholne ke liye); app na ho to `browser_fallback_url` ya Play Store. Pehle ACTION_VIEW se "App nahi mila" aata tha.
- **2026-10-18 — ANVAlert bridge** (MEXA SCALP ke liye, sab apps me available)
  - WebView me Web Speech / Notification API nahi hote — isliye native bridge `ANVAlert`:
    `speak()` (Android TextToSpeech, Hindi → English-India fallback), `notify()` (high-priority "Alerts" channel, tap par app khule),
    `vibrate()`, `notifPerm()` / `requestNotif()` (Android 13+ POST_NOTIFICATIONS)
  - Manifest me `VIBRATE` permission add
  - TTS lazy start hota hai (pehli call par) — jo apps use nahi karte unpar koi load nahi
- Pehle se: ANVSaver, ANVScreen (keep screen on), ANVSteps, ANVGeo + background GPS service, license option

## Decisions
- Naye bridges hamesha "opt-in by call": page call kare tabhi kaam, warna kuch nahi.

## Pending
- [ ] VOICE RATE ka APK naye workflow se banao (URL https://ankushchhajed7-cmd.github.io/VOICE-RATE/, package com.ankushnewvision.voicerate) aur Sarvam mic test karo
- [ ] MEXA SCALP ka APK naye workflow se banao aur Voice / Notif / Vibrate / Screen ON test karo
