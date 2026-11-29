<img width="2560" height="760" alt="image" src="https://github.com/user-attachments/assets/552ee9ff-f7df-4e87-ad31-272e6d0e34cb" />

<p align="center">
  A customizable, portable game launcher for Windows. Keep every game in one place, make it look the way you want, and launch it with a click or a controller.
</p>

---

## What it does

Horizon is a desktop game launcher in the style of GOG Galaxy. Add your games, give them your own artwork, sort them into categories, and play.

- **Add games your way:** drag in an `.exe` or shortcut, browse for one, or use a launch link such as `steam://rungameid/730`. Set launch arguments per game.
- **Make it yours:** rename games and set your own cover art, background and logo. Pick from six built-in themes or build your own, and scale the text and game size.
- **Stay organized:** sidebar categories you can rename and drag into order, favorites, tags, filters, search, notes, and sorting by recently added, A to Z, recently played or most played.
- **Import fast:** pull in installed Steam games with their artwork, or scan a folder and choose which games to add.
- **Right-click menu:** a Steam-style menu with Play, Favorite, categories, tags, notes, rename and properties.
- **Multi-select:** Ctrl-click or Shift-click several games to favorite, move, tag or remove them together.
- **Stats:** track playtime for games launched from an `.exe`, with charts for most played and time per category.
- **Controller support:** navigate and launch with a gamepad.
- **Extras:** random game button, grid or list view, sound effects, close-to-tray, start with Windows, and a custom global shortcut.
- **Portable:** your library, settings and artwork live in a `HorizonData` folder next to the app, so you can copy it to another PC.

## Controller controls

| Button | Action |
| --- | --- |
| D-pad / left stick | Move between games |
| A | Launch the selected game |
| X | Favorite or unfavorite |
| Y | Random game |
| LB / RB | Previous or next category |
| Start | Open settings |
| B | Close a dialog |

## Run it

You need [Node.js](https://nodejs.org) (LTS).

```bash
npm install
npm start
```

## Build a Windows app

```bash
npm run dist
```

The installer and a portable `.exe` appear in the `dist/` folder. Put the portable `.exe` in its own folder so `HorizonData` is created beside it.

## Your data

Everything is stored in `HorizonData`:

| File | Contents |
| --- | --- |
| `library.json` | Games, categories, tags, themes and view settings |
| `settings.json` | Close-to-tray and shortcut settings |
| `artwork/` | Every image you import |

To update the app without losing anything, back up `HorizonData`, replace the app files, rebuild, and put the folder back.

## Notes

- Playtime is only tracked for games launched directly from an `.exe`. Games launched through Steam are not tracked.
- Horizon is not affiliated with Valve, Steam, GOG or any game publisher. Game names and artwork belong to their owners.

Built with [Electron](https://www.electronjs.org).



<img width="1280" height="640" alt="image" src="https://github.com/user-attachments/assets/d92b06e8-87a7-4703-800f-9bdee99d0970" />
