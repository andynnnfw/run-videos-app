# 🎬 Run Videos

A simple Android app, inspired by streaming platforms, that shows an episode page and plays its video in full screen. I built it as a class project.

## ✨ Features

- **Episode page** with cover image, title, year, episode number, star rating and description
- **Play button** that opens the video player
- **Video player** in landscape and full screen, with playback controls (`MediaController`)
- **Offline playback**: the video is bundled inside the app, so no internet connection is needed

## 🛠️ Tech Stack

| Item | Details |
|---|---|
| Language | Java 11 |
| UI | XML layouts, ConstraintLayout, NestedScrollView |
| Video | `VideoView` + `MediaController` |
| Libraries | AndroidX AppCompat, Activity KTX, Material Components |
| Build | Gradle 9.5.0 (Kotlin DSL), Android Gradle Plugin 9.3.3 |
| SDK | Min 24 (Android 7.0), Target 37 |

## 📁 Project Structure

```
app/src/main/
├── java/com/anderson/runvideos/
│   ├── MainActivity.java      # Episode page
│   └── PlayerActivity.java    # Full-screen video player
├── res/
│   ├── layout/                # Screen layouts
│   ├── drawable/              # Cover, play button and backgrounds
│   ├── raw/                   # Video file
│   └── values/                # Strings, colors and themes
└── AndroidManifest.xml
```

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/andynnnfw/run-videos-app.git
   ```
2. Open the folder in a recent version of **Android Studio**.
3. Wait for the Gradle sync to finish.
4. Select an emulator or a physical device (Android 7.0 or higher).
5. Click **Run ▶️**.

## 📱 How It Works

1. The app opens on `MainActivity`, which shows the episode information.
2. Tapping the play button starts `PlayerActivity` through an `Intent`.
3. `PlayerActivity` loads the video from `res/raw` and starts playing it automatically.

## 📚 What I Practiced

- Building layouts with ConstraintLayout
- Navigating between Activities
- Playing local videos on Android
- Organizing strings, colors and drawables as resources

## 🔮 Possible Improvements

- List with multiple episodes (`RecyclerView`)
- Streaming videos from the internet
- Saving the playback position
- Better accessibility, such as a description for the play button

## ⚠️ Disclaimer

This is an educational project with no commercial purpose. *Boruto: Naruto Next Generations*, its images and video belong to their respective owners.

## 👤 Author

**Anderson Melo do Nascimento**
[GitHub](https://github.com/andynnnfw) · [LinkedIn](https://linkedin.com/in/andynnnfw)
