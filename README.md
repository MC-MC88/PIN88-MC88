<div align="center">

<img src="images/banner.svg" alt="Pin88, bookmarks that stay on your device" width="100%">

<br>

**A bookmark manager that runs in your browser. No account, no server, no install.**

<br>

[![Live demo](https://img.shields.io/badge/Live_demo-open_the_app-d6f32f?style=for-the-badge&logo=githubpages&logoColor=1a1a1a)](https://mc-mc88.github.io/PIN88-MC88/)
[![HTML5](https://img.shields.io/badge/HTML5-ff8b8b?style=for-the-badge&logo=html5&logoColor=1a1a1a)](#)
[![CSS3](https://img.shields.io/badge/CSS3-7bc4ff?style=for-the-badge&logo=css3&logoColor=1a1a1a)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-fbd24c?style=for-the-badge&logo=javascript&logoColor=1a1a1a)](#)
[![Dependencies](https://img.shields.io/badge/Dependencies-0-d6f32f?style=for-the-badge)](#)
[![PWA](https://img.shields.io/badge/PWA-installable-7bc4ff?style=for-the-badge&logo=pwa&logoColor=1a1a1a)](#-quick-start)
[![Languages](https://img.shields.io/badge/Languages-EN_%7C_FR_%7C_AR-ff8b8b?style=for-the-badge)](#-features)
[![Local only](https://img.shields.io/badge/Data-100%25_local-a67cda?style=for-the-badge&logoColor=white)](#-faq)
[![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-1a1a1a?style=for-the-badge)](license)

</div>

<img src="images/divider.svg" alt="" width="100%">

## 📸 Preview

<table>
<tr>
<td align="center" width="33%"><img src="images/screenshot-light.png" alt="Light theme" width="100%"><br><sub><b>Light</b></sub></td>
<td align="center" width="33%"><img src="images/screenshot-blue.png" alt="Blue theme" width="100%"><br><sub><b>Blue</b></sub></td>
<td align="center" width="33%"><img src="images/screenshot-dark.png" alt="Dark theme" width="100%"><br><sub><b>Dark</b></sub></td>
</tr>
</table>

<img src="images/divider.svg" alt="" width="100%">

## ✨ Features

| | |
|---|---|
| 🗂️ **Folders** | Create, rename and delete them. Deleting a folder moves its bookmarks to another one, nothing is lost. |
| 📌 **Pin and sort** | Pin favorites to the top. Sort by newest, A to Z or most used. |
| 🔎 **Search** | Filters by title or address as you type. |
| ✅ **Select and move** | Select several bookmarks to move or delete them together. On desktop, drag a bookmark onto a folder tab. |
| ↩️ **Undo** | Every delete shows a 6-second Undo button. |
| 🖼️ **Icons** | Site favicon, your own upload, or a colored letter tile when neither is available. |
| 📥 **Browser import** | Import the bookmarks file exported from Chrome, Edge, Firefox or Safari. Your browser folders are kept. |
| 📤 **Share and backup** | Send one folder through your phone's share sheet, or export everything as JSON. Duplicates are skipped on import. |
| 💾 **Safe storage** | Data lives in IndexedDB, far beyond the 5 MB localStorage limit. A reminder appears when your last backup is 30 days old. |
| 📱 **Installable** | Add it to your home screen and use it offline like a native app. |
| 🌍 **Three languages** | English, French and Arabic, with full right-to-left layout. Follows your device language. |
| 🎨 **Three themes** | Light, blue and dark. Follows your system on first launch, then remembers your choice. |

<img src="images/divider.svg" alt="" width="100%">

## 🚀 Quick start

1. **Try it locally.** Open `index.html` in any modern browser.
2. **Install it as an app.** Host the folder over HTTPS (GitHub Pages works), open the link on your phone, then choose *Add to Home screen* or *Install*. The service worker needs HTTPS or `localhost`.
3. **Tap `+`**, paste a URL, pick a folder, save. The title fills in from the domain.
4. **Export now and then** with the download button, so you always have a copy.

**Shortcuts:** `/` focuses search · `Esc` closes any window · `Enter` saves.

```
Pin88/
├── index.html
├── manifest.json
├── sw.js
└── images/
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-maskable-512.png
    ├── banner.svg
    ├── divider.svg
    └── placeholder.svg
```

<img src="images/divider.svg" alt="" width="100%">

## ❓ FAQ

<details>
<summary><b>Where are my bookmarks stored?</b></summary>
<br>
In your browser's IndexedDB, in a database named <code>pin88</code>. Data saved by older versions in localStorage (<code>pin88_data_v1</code>) is moved over automatically on first launch. Theme, sort and language choices stay in localStorage. Nothing is sent to a server.
</details>

<details>
<summary><b>What if I clear my browser data?</b></summary>
<br>
Your bookmarks are lost. Export a backup regularly and import it to restore. Pin88 reminds you when your last backup is 30 days old.
</details>

<details>
<summary><b>How do I import my browser bookmarks?</b></summary>
<br>
Export them to an HTML file first. Chrome and Edge: Bookmark manager, menu, Export bookmarks. Firefox: Bookmarks, Manage, Import and Backup, Export to HTML. Safari: File, Export, Bookmarks. Then tap Import in Pin88 and pick the file. Only web links are imported, and duplicates are skipped.
</details>

<details>
<summary><b>How do I share a folder?</b></summary>
<br>
Open the folder's tab, tap Share, then Send. The other person taps Import in Pin88 and picks the file. The All tab can't be shared, open a single folder first.
</details>

<details>
<summary><b>Does it work offline?</b></summary>
<br>
Yes. After your first visit to the hosted or installed app, everything works without a connection. Site favicons and fonts are cached once seen, and letter tiles fill in for any icon not yet loaded.
</details>

<img src="images/divider.svg" alt="" width="100%">

## 🤝 Contributing

Ideas, fixes and translations are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) to get started, and see what changed in the [CHANGELOG](CHANGELOG.md).

<img src="images/divider.svg" alt="" width="100%">

## 📞 Contact

<div align="center">

[![Email](https://img.shields.io/badge/Email-mohamed005cheikh@gmail.com-d14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohamed005cheikh@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-+222_30_72_64_75-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/22230726475)
[![GitHub](https://img.shields.io/badge/GitHub-MC--MC88-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MC-MC88)

<br>

*Everything stays local.*

## 📄 License

<sub>CC BY-NC-SA 4.0 · © 2026 Mohamed Cheikh, MC88 · <a href="license">License</a></sub>

</div>
