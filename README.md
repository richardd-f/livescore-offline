# 🏆 Offline Livescore Counter WebApp

#### Livescore Counter app, with separated display window and control window.
#### This project is designed to run entirely offline (via `file://`) while providing a clean, "broadcast-ready" scoreboard for viewers and a separate control panel for the operator.
#### While the app doesnt need web-server, it still need an internet connection for TailwindCDN.
---

## 🚀 Features

* **Dual-Window Sync:** Control the main scoreboard from a separate, popup window.
* **Customizable Team Amount & Name.**
* **Security Optimized:** Uses the `postMessage` API to ensure the two windows can communicate even when running as local files in Chrome/Edge.
* **Broadcast Ready:** High-contrast, dark-mode design optimized for OBS capture or big-screen projection.

---

## 📂 File Structure

* `display.html` — The main scoreboard (open this first).
* `controller.html` — The admin panel to manage scores and team names.

---

## 🛠 How to Use

1.  **Clone the Repo:**
    ```bash
    git clone [https://github.com/richardd-f/livescore-offline.git](https://github.com/richardd-f/livescore-offline.git)
    ```
2.  **Launch the App:** Open `display.html` in your favorite browser.
3.  **Open Controller:** Click the **"Open Controller"** button on the display page. A small popup will appear.
4.  **Live Updates:** Type team names or click the score buttons in the controller. Changes reflect instantly on the display window.

---

## ⚠️ Cross-Origin Security Notes

Browsers like **Chrome** and **Edge** often block direct DOM access when running files locally (`file:///`). 

**This app solves this by using `window.postMessage`.** If you encounter issues:
1. Ensure both `display.html` and `controller.html` are in the **same folder**.
2. If the windows still won't talk, try opening the files in **Firefox**, which has more relaxed security for local file communication.
3. For the best experience, use a local server extension like **VS Code Live Server**.

---

## ⚙️ Technical Architecture

The app uses a **Parent-Child** communication bridge:
* **The Parent (`display.html`)** listens for "message" events.
* **The Child (`controller.html`)** sends data packets containing the current score and team names using `window.opener.postMessage(data, '*')`.
* **TailwindCSS CDN**

---
*Created by [Richard F](https://github.com/richardd-f)*
