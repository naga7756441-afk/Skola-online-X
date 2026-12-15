# Škola Online X

**Unofficial Android client for [Škola OnLine](https://www.skolaonline.cz) — with a design you build yourself.**

> 🇨🇿 Neoficiální Android klient pro Školu OnLine s vlastním vzhledem — skleněné UI, animované pozadí, vlastní fotky, widget, kalkulačka průměru a chování.

---

## ✨ Features

**School**
- 📊 **Grades**: subject averages, overall average, latest grades, weights
- 🧮 **Average calculator**: "what if I get a 3 with weight 5?" and "what grade do I need for a 2.0?"
- 📅 **Timetable**: week view, substitutions and cancelled lessons highlighted, current lesson marked
- 📝 **Homework** with deadlines ("tomorrow", "in 3 days")
- ✉️ **Messages** (Zprávy), unread ones marked
- 👍 **Behaviour**: praise and warnings
- 🚫 **Absences** per subject with the school's limit
- 🔔 **Notifications** for new grades

**Design**
- 🪟 Glass, solid or outline cards; corner radius, opacity and glowing border
- 🌈 Background: solid color, gradient, animated shimmer, or **your own photo with blur**
- 🖼️ Your own photo on the **loading screen**
- 🧩 **Home screen widget** (next lesson + latest grade) with theme colors or your photo
- 🎨 7 presets + save your own designs
- 🔣 6 app icon variants + a home screen shortcut with your own photo
- 🌍 Languages: **Čeština · English · Русский** (switch instantly)

## 🔑 Login

Just your **Škola OnLine username and password** — the same ones you use on the website or in the official app. No school address needed.

Parent accounts are supported; the app shows the first child.

## 📲 Install

Download `app-sol-*.apk` from [Releases](../../releases), open it on your phone and allow installing from unknown sources.

Requires Android 8.0+.

## 🛠️ Build from source

1. Open the project in **Android Studio**.
2. Select the build variant **`solDebug`** (**View → Tool Windows → Build Variants**).
3. **Build → Generate App Bundles or APKs → Generate APKs**.

Or from the terminal (use Android Studio's JDK):

```bash
./gradlew assembleSolDebug
```

**Tech:** Kotlin · Jetpack Compose · Material 3 · OkHttp · kotlinx.serialization · WorkManager · Glance (widget)

> The same codebase also builds **Bakalar X** — the same app for Bakaláři (build variant `bakalariDebug`).

## 🔒 Privacy

- Your **password is never stored**. Only an encrypted login token is kept on your phone.
- The app talks **directly to Škola OnLine servers**. No other servers, no analytics, no ads.
- Photos you pick stay inside the app on your device.

## ⚠️ Disclaimer

This is an **unofficial** project and is not affiliated with or endorsed by Škola OnLine or BAKALÁŘI software s.r.o..
It uses the same API as the official mobile app, which may change at any time.

---

Made by **W1CKIX** · [github.com/naga7756441-afk](https://github.com/naga7756441-afk)
