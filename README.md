# Home Tab

A calm, private new-tab page for Chrome: a big clock, your own apps, and the widgets you actually use.

![Home Tab](assets/screenshot.jpg)

## What it does

- **Clock and wallpaper** – a large clock that can sit behind the hills in your wallpaper, with colours, size and position you choose.
- **3D wallpapers from your own photos** – an on-device depth model puts the clock behind the subject. Your photo never leaves your computer.
- **Your apps** – paste a link and Home Tab finds the name and icon. Drag to reorder.
- **One search box** – for your apps and the web (Google, Claude, ChatGPT, Perplexity and more). Start typing anywhere.
- **Modes** – for example Chill and Work, each with its own apps, wallpaper and clock.
- **Widgets** – to-do, notes, sticky note, Pomodoro, world clock, weather, calendar, events, app folders, Gmail accounts, GitHub, GitLab, Jira and Pinterest.
- **Keep watching** – pick up where you left off on Prime Video, Netflix and JioHotstar.

## Install

1. Download or clone this repository.
2. In Chrome, open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select this folder.
4. Open a new tab.

## Privacy

Home Tab has no server, no analytics and no ads. Your settings, notes, apps, wallpapers and watch progress stay in your browser.

It only goes online for the features you use: app icons, weather from Open-Meteo, the optional depth model from Hugging Face, and the widgets you connect yourself. Sign-in tokens you add stay in your browser and are left out of backups. Updates are never installed automatically.

| Permission | Why |
| --- | --- |
| Storage | Save your settings, notes and wallpapers on this computer |
| Favicon | Show site icons for your apps |
| Location | Local weather, only if you allow it (you can type a city instead) |
| Access to sites | Find app icons, show your Gmail accounts and read watch progress on streaming sites |

## Credits

- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT) and [Depth Anything V2 Small](https://huggingface.co/onnx-community/depth-anything-v2-small) (Apache-2.0) power the 3D wallpapers.
- [Open-Meteo](https://open-meteo.com/) provides weather data.
- [Oswald](https://fonts.google.com/specimen/Oswald) and [Inter](https://rsms.me/inter/) fonts (SIL Open Font License).

## License

[MIT](LICENSE).
