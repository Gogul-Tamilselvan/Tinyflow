<div align="center">

# TinyFlow

**Offline voice typing for Windows**

Click the floating mic, speak, and click again to type into the field you were using.

<img src="screenshots/mic.png" alt="Idle microphone" width="215"> <img src="screenshots/listening.png" alt="Live waveform while listening" width="215">

**[Download TinyFlow for Windows x64](https://github.com/Gogul-Tamilselvan/Tinyflow/releases/latest/download/TinyFlow-Setup-x64.exe)** · [Release notes](https://github.com/Gogul-Tamilselvan/Tinyflow/releases/latest)

English included · Optional language packs · No account required

</div>

![TinyFlow dashboard with microphone activity, language selection and the latest transcript](screenshots/dashboard.png)

## Your first dictation

1. Run **TinyFlow-Setup-x64.exe**. If TinyFlow is already running, choose **Exit app** first.
2. Open Notepad and click where you want the text to appear.
3. Hold <kbd>Ctrl</kbd> + <kbd>Space</kbd>. When the orange waveform appears, say “Please send me the notes before the meeting.”
4. Release <kbd>Space</kbd> and keep the cursor in place. TinyFlow inserts the finished transcript. You decide when to send it.

Prefer the mouse? Click the floating mic once to start and again to finish. Drag it anywhere on the screen.

| To… | Do this |
| --- | --- |
| Cancel without typing | Press <kbd>Esc</kbd> while listening |
| See live text or change settings | Right-click the mic or open TinyFlow from the system tray |
| Recover text that didn't appear | Open **Dashboard → Last transcript → Copy text** |
| Keep dictation available in the background | Close the dashboard and leave the tray icon running |
| Stop TinyFlow completely | Choose **Exit app** |

## Dictate in Tamil and other languages

English works immediately, even offline. To add Tamil, open **Languages**, select **Tamil**, then click **Download**. If another language shares a pack you already have, choose **Enable** instead.

![English and Tamil installed for offline dictation](screenshots/languages.png)

**Automatic** chooses one installed language per recording. For short phrases, select a specific language under **Spoken language**. If you switch languages, finish the first recording and start another.

<details>
<summary>See the language picker and removal confirmation</summary>

![Spoken language menu with Automatic, English and Tamil](screenshots/picker.png)

Choose **Remove** beside an optional language to review the change. **Cancel** keeps it available. English stays installed.

![Confirmation before removing Tamil](screenshots/remove.png)

</details>

## Privacy and offline use

TinyFlow runs speech recognition on your PC using [TinyASR](https://github.com/dkaraush/tinyasr). Audio is processed in memory. The latest transcript stays in memory until the next successful recording or until you exit. Once inserted, the text is handled by the receiving app.

Optional [language packs](https://huggingface.co/TelegramMessenger/TinyASR) require an internet connection for the initial download. TinyFlow checks each download against its expected SHA-256 hash. Packs and preferences live in `%LOCALAPPDATA%\TinyFlow\models` and survive uninstalling the app.

## Troubleshooting

- **Flat waveform?** Check the default input device and allow desktop apps to use your microphone in Windows privacy settings.
- **Shortcut already in use?** Use the floating mic. Each recording ends automatically after three minutes.
- **Text missing?** Keep the original field focused. Some custom editors and administrator windows block automatic typing. Use **Copy text** to paste manually. Avoid dictating sensitive information.
- **Starting at sign-in?** Change this in **Windows Settings → Apps → Startup**.

This repository distributes the Windows installer through [GitHub Releases](https://github.com/Gogul-Tamilselvan/Tinyflow/releases). The installer includes third-party licenses and notices.
