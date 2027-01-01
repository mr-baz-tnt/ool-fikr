<div align="center">

<img src="docs/assets/icon.png" alt="Ool Fikr Icon" width="96" />

# أوول فكر — Ool Fikr

**صندوق أفكار هادي للأندرويد — بدون تواريخ، بدون ضغط، وبدون ذنب.**  
*A calm Android idea box — no dates, no pressure, and no guilt.*

<br />

[![Download OolFikr v1.3.0](https://img.shields.io/badge/Download_APK-v1.3.0-4A6B5D?style=for-the-badge&logo=android&logoColor=white)](https://github.com/mr-baz-tnt/ool-fikr/releases/download/v1.3.0/OolFikr-v1.3.0.apk)
[![All Releases](https://img.shields.io/badge/Releases-GitHub-2F2A26?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mr-baz-tnt/ool-fikr/releases)

**[العربية](#-أوول-فكر)** · **[English](#-english)** · **[لقطات الشاشة / Screenshots](#-لقطات-الشاشة--screenshots)** · **[الخصوصية / Privacy](https://mr-baz-tnt.github.io/ool-fikr-privacy/)** · **[الموقع / Website](https://ahmedbaz.pages.dev)**

</div>

---

<div dir="rtl">

## 🌿 أوول فكر

### ليه عملنا «أوول فكر»؟

كلنا بتجيلنا أفكار حلوة في لحظات عشوائية — وإحنا ماشيين، قبل النوم، أو في نص اليوم — وبعد شوية بتتبخّر. تدوين الفكرة بسرعة مش رفاهية؛ هو اللي بيصفّي الدماغ وينقذها قبل ما تضيع.

عملنا **«أوول فكر»** عشان يقدّملك المساحة دي من غير الدوشة المعتادة: مفيش تواريخ استحقاق، مفيش أرقام حمرا أو عدّادات إنجاز بتحسّسك بالتقصير، ومفيش أي ضغط. تطبيق مصمّم بوعي لعقول الـ **ADHD** ولكل حد بيتعب من زحمة التطبيقات التقيلة — تحط فيه فكرتك بالصوت أو الكتابة وتسيبها ترتاح لحد ما تحب ترجعلها.

### ⬇️ التحميل والتثبيت (`v1.3.0`)

- **تحميل مباشر**: [**OolFikr-v1.3.0.apk**](https://github.com/mr-baz-tnt/ool-fikr/releases/download/v1.3.0/OolFikr-v1.3.0.apk)
- **الحجم**: **35.4 MB** (`37,170,874` bytes) · **أندرويد 8.0 أو أحدث** (`arm64-v8a`)
- **التحقق (SHA-256)**:
  ```text
  687338daa0b49e373c2f60beeeba06a698fc794f696cc87d816d0b4b5c3ec489
  ```
- **طريقة التثبيت**: بعد ما تحمّل الملف، افتحه من الإشعارات أو مدير الملفات، واسمح بالتثبيت من هذا المصدر لو الموبايل طلب منك. لو `v1.2.0` أو أي إصدار سابق متثبّت عندك، هيتحدّث فوقه مباشرة مع الحفاظ على أفكارك.

> **ملاحظة ثقة وتوزيع واضحة**  
> التطبيق متاح حاليًا كملف APK على GitHub لأنه في مرحلة **الاختبار المغلق قبل النشر على Google Play**. المستودع ده مخصّص **للإصدارات والملفات التعريفية فقط** (الكود المصدري للتطبيق خاص وغير منشور هنا). تقدر تراجع تفاصيل التعامل مع البيانات في [**سياسة الخصوصية**](https://mr-baz-tnt.github.io/ool-fikr-privacy/).

### ✨ إيه اللي بيشتغل أوفلاين؟ وإيه الاختياري؟

بصراحة كاملة، دي تفاصيل التشغيل بدون أي مبالغة:

- **بيشتغل 100% أوفلاين فورًا (من غير حساب أو مفتاح أو نت):**
  - التسجيل السريع بالكتابة وحفظ الأفكار فورًا على جهازك.
  - التصنيف المحلي والبحث وتثبيت الأفكار.
  - مسار الخطوات: الخطوة الحالية مميّزة فوق بزراير مباشرة (`تمت` / `أجّلها`)، **وباقي الخطوات (المعلّقة والمكتملة والمؤجّلة) بتعرض نصها بهدوء** عشان تكون شايف الصورة كاملة، ولمس أي سطر بيفتح خياراته (`تمت` / `تخطي` / `عدّل` / `امسح`).
  - نسخ احتياطي مشفّر بالكامل (`.oolfikr`) بكلمة سر بإيدك أنت بس (`PBKDF2-HMAC-SHA256` + `AES-256-GCM`) — من غير أي سحابة أو استرجاع لو نسيت كلمة السر.

- **بيحتاج تحميل اختياري مرة واحدة جوه التطبيق:**
  - **الإملاء الصوتي الأوفلاين (Whisper)**: تقدر تحمّله من `الإعدادات ← الصوت` بنسختين (**متوسطة ~375 MB** أو **كاملة ~1,040 MB**، مع تحقق `SHA-256` لكل ملف). بعد التحميل بيحوّل الكلام لنص على جهازك بدون نت، لكن **دقته مع اللهجة المصرية والكلام المختلط عربي/إنجليزي بتختلف حسب الموبايل وحجم النسخة**.
  - محرك صوت الجهاز الافتراضي (`صوت الجهاز`) ممكن يستخدم خدمة التعرف على الكلام الخاصة بنظام موبايلك أونلاين حسب إعدادات جهازك ونوعه.

- **اختياري تمامًا تحت «إعدادات متقدمة (اختياري)»:**
  - لو حبيت، تقدر توصل مفتاح API خاص بيك (Gemini أو مزوّد متوافق مع OpenAI).
  - **شفافية كاملة:** عند تفعيل الميزات الأونلاين وموافقتك، **نص الفكرة بيتبعت** للمزوّد للتصنيف أو «صنفرة وتلميع»، **والصوت المسجّل كمان بيتبعت لـ Gemini** فقط لما تشغّل خيار «تحويل الصوت عبر المزوّد». من غير تفعيلها والموافقة عليها، مفيش حاجة بتتبعت.

### 🎨 تجربة هادية بدون ضغط

- **مجاني 100%**: بدون إعلانات، بدون اشتراكات، بدون حسابات، وبدون تتبّع.
- **ميكروفون واضح وموجات صوتية حيّة**: أيقونة ميكروفون واضحة، وموجات صوتية تفاعلية مع **عدّاد زمني حي وقت التسجيل فقط**، وزراير `إيقاف مؤقت` / `إيقاف وحفظ` / `إلغاء`، وشارة واضحة للمحرك واللغة النشطة.
- **الالتقاط السريع من أي مكان (جديد في `v1.3.0`)**: زر **مركز التحكم** (`قول فكرة` — يشتغل حتى فوق شاشة القفل)، **ويدجت `1×1` و`2×1`** للشاشة الرئيسية، و**اختصارات سريعة** — كل ده بدون أي خدمات شغالة في الخلفية أو استهلاك بطارية.
- **مظهرين مريحين للعين**: **ورقي دافئ** و**داكن ليلي**، وواجهة كاملة بالعربي (RTL) والإنجليزي (LTR) مع محاذاة تلقائية لكل فقرة.

</div>

---

## 🌿 English

### Why We Built Ool Fikr

Good thoughts show up at random moments — on a walk, right before sleep, in the middle of the day — and vanish minutes later. Getting them out quickly clears mental noise without turning your notes into another backlog.

**Ool Fikr** gives you that space with zero friction: no due dates, no red numbers, no streaks, and no guilt. Designed consciously for **ADHD minds** and anyone tired of noisy, overloaded apps — capture a thought by voice or typing and let it sit calmly until you want to come back to it.

### ⬇️ Download & Install (`v1.3.0`)

- **Direct download**: [**OolFikr-v1.3.0.apk**](https://github.com/mr-baz-tnt/ool-fikr/releases/download/v1.3.0/OolFikr-v1.3.0.apk)
- **Size**: **35.4 MB** (`37,170,874` bytes) · **Android 8.0+** (`arm64-v8a`)
- **SHA-256 Checksum**:
  ```text
  687338daa0b49e373c2f60beeeba06a698fc794f696cc87d816d0b4b5c3ec489
  ```
- **How to install**: Open the downloaded APK from your notifications or file manager and allow installing from this source if Android asks. If `v1.2.0` or earlier is already installed, it updates in place while preserving your local ideas.

> **Trust & Distribution Note**  
> Ool Fikr is currently distributed as a GitHub APK while completing **closed testing ahead of Google Play**. This repository hosts **signed releases and public documentation only** — the app source code is private and not published here. Read exactly how data is handled in the [**Privacy Policy**](https://mr-baz-tnt.github.io/ool-fikr-privacy/).

### ✨ What Works Offline vs. What Is Optional

Plain and honest breakdown:

- **100% Offline Out of the Box (no account, no key, no internet):**
  - Instant typing capture and local storage on your device.
  - Local sorting, categories, pinning, and instant search (with Arabic normalization).
  - Step trails: your active step is highlighted with quick `Done` / `Skip for now` actions, while **pending, done, and skipped steps display their actual text in subtle muted styling** (tap any step row to expand `Done`, `Skip`, `Edit`, `Delete`).
  - Password-encrypted `.oolfikr` backup export/import (`PBKDF2-HMAC-SHA256` + `AES-256-GCM`) — zero cloud and no recovery if you lose the password. Keys, settings, and pending audio are never included.

- **Requires an Optional One-Time In-App Download:**
  - **Offline Whisper Voice (`Settings → Voice`)**: Download either the **Compact multilingual (~375 MB)** or **Full-size multilingual (~1,040 MB)** package (SHA-256 verified). After downloading, transcription runs locally on your phone with no internet — however, **accuracy on Egyptian dialect and mixed Arabic/English speech varies by phone and package size**.
  - Android's default **`On-device`** system speech option may use your phone vendor's speech service online depending on device settings.

- **Strictly Optional Under `Advanced (Optional)`:**
  - You can optionally connect your own API key (Gemini or an OpenAI-compatible endpoint).
  - **Full honesty:** When you enable those toggles and accept consent, **idea text** is sent to your chosen provider for sorting and Polish — and **recorded audio is also sent to Gemini** whenever `Voice transcription` is turned on. Nothing is sent if these toggles remain off.

### 🎨 Calm, Pressure-Free Experience

- **100% Free**: No ads, no subscriptions, no accounts, and zero tracking.
- **Clear Live Voice Capture**: Crisp microphone trigger, **live amplitude waveform + active recording timer** (shown strictly while recording), `Pause / Resume`, `Stop & Save`, and `Cancel` controls, plus a clear active engine/language badge.
- **One-Tap Quick Capture (New in `v1.3.0`)**: **Quick Settings Tile** (`Quick Idea` — works even over the lock screen), **`1×1` & `2×1` Jetpack Glance widgets**, and **static & pinned Home shortcuts** — zero background listeners and zero battery drain.
- **Two Quiet Themes**: **Warm Paper** and **Night Ink**, with full bilingual support (Arabic RTL & English LTR) and per-paragraph auto-directionality.

---

## 📸 لقطات الشاشة / Screenshots

<div align="center">

| الرئيسية (عربي)<br/>*Home (AR)* | الرئيسية (إنجليزي)<br/>*Home (EN)* | التسجيل (موجات حيّة وعدّاد)<br/>*Live Waveform & Timer* | صندوق الأفكار<br/>*Ideas & Category Rail* |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/01-home-dark-ar.jpg" alt="Home Screen Arabic" width="200" /> | <img src="docs/screenshots/04-home-dark-en.jpg" alt="Home Screen English" width="200" /> | <img src="docs/screenshots/05-recording-dark-en.jpg" alt="Live Recording Waveform and Timer" width="200" /> | <img src="docs/screenshots/02-ideas-dark-ar.jpg" alt="Ideas Screen" width="200" /> |

| تفاصيل الفكرة (عربي)<br/>*Idea Detail (AR)* | تفاصيل الفكرة (EN + BiDi)<br/>*Idea Detail (EN + BiDi)* | الإعدادات<br/>*Settings Hub* | إعدادات متقدمة (اختياري)<br/>*Advanced (Optional)* |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/03-detail-dark-ar.jpg" alt="Idea Detail Arabic" width="200" /> | <img src="docs/screenshots/06-detail-dark-en.jpg" alt="Idea Detail English and BiDi" width="200" /> | <img src="docs/screenshots/07-settings-hub-dark-en.jpg" alt="Settings Hub" width="200" /> | <img src="docs/screenshots/08-provider-guide-dark-en.jpg" alt="Advanced Optional Provider Settings" width="200" /> |

| الالتقاط السريع (صوت)<br/>*Quick Capture (Voice)* | إعدادات الالتقاط السريع<br/>*Quick Capture Settings* | ويدجت الشاشة (`1×1` و `2×1`)<br/>*Home Widgets (`1×1` & `2×1`)* |
| :---: | :---: | :---: |
| <img src="docs/screenshots/09-quick-capture-voice.png" alt="Quick Capture Voice Overlay" width="200" /> | <img src="docs/screenshots/10-quick-capture-settings.png" alt="Quick Capture Settings" width="200" /> | <img src="docs/screenshots/11-home-widgets.png" alt="1x1 and 2x1 Home Screen Widgets" width="200" /> |

</div>

---

<div align="center">

### Mr.B Projects Dump

بص بصة — يمكن تلاقي حاجة تانية تنفعك  
*Take a look around — you might find something useful*

[![Website](https://img.shields.io/badge/Website-ahmedbaz.pages.dev-2F2A26?style=flat-square&logo=googlechrome&logoColor=white)](https://ahmedbaz.pages.dev)
[![TikTok](https://img.shields.io/badge/TikTok-@mr.bprojects-000000?style=flat-square&logo=tiktok&logoColor=white)](https://www.tiktok.com/@mr.bprojects)
[![Instagram](https://img.shields.io/badge/Instagram-@mr.bprojects-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/mr.bprojects/)
[![Facebook](https://img.shields.io/badge/Facebook-mrbprojectsdump-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/mrbprojectsdump/)
[![GitHub](https://img.shields.io/badge/GitHub-mr--baz--tnt-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/mr-baz-tnt)

</div>
