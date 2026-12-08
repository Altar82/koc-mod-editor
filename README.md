# KO City Mod Editor

A simple tool to make **cosmetic mods** for *Knockout City* (Private Server Edition) and to
share them with your friends through the **Mod Hub**. Change how balls, effects, menus, outfits
and sounds **look**, preview the result, apply it to your game — and put everything back to
original with one click whenever you want.

![The main window — the game-folder bar at the top, the categories on the left, the file list in the middle, and the preview on the right.](docs/img/01-main.png)

---

## ⚠️ Read this first — use at your own risk

- This is a **fan-made, unofficial** tool. You use it **entirely at your own risk**. The author is
  not responsible for anything that happens to your game, your account or your computer.
- The editor is meant for **cosmetic changes only** (textures, colours, sounds). Files that control
  how the game *works* (scripts, maps, game rules) are shown **read-only** so you cannot break them
  by accident.
- Modding is for **your own game**. Don't use it to cheat, to impersonate other players, or to ruin
  matches for other people.

### If something goes wrong — how to fix it (always works)

Every change the editor makes can be undone, and even if everything looks broken you can get a
**100% clean game back** like this:

1. **First, the easy way:** open the editor, click **RESTORE ORIGINAL GAME**. This removes every mod
   and puts the original game files back.
2. **If it's still broken:** verify or reinstall the game files.
   - **On Steam:** right-click *Knockout City* → **Properties** → **Installed Files** →
     **Verify integrity of game files**. Steam re-downloads anything that was changed.
   - **Or the sure way:** delete the game folder and reinstall it. Your mods and settings live in a
     **separate** folder (see below), so reinstalling the game does **not** delete your work.

> You cannot permanently damage anything: the worst case is "reinstall the game folder", and you're
> back to normal.

---

## Install

1. Download **`KOC_ModEditor_Setup.exe`** from the Releases page.
2. Double-click it and follow the installer. It installs the program and adds a Start-menu / desktop
   shortcut.
3. The **first time** Windows may show a blue **"Windows protected your PC"** box (SmartScreen),
   because the app isn't signed by a big company. Click **More info → Run anyway**. This is normal
   for small community tools.
4. The app **updates itself**: when a newer version is released, it downloads and installs it on
   start, so you always have the latest one.

> *(When the blue SmartScreen box appears, click **More info**, then the **Run anyway** button that
> shows up.)*

### Where your files are kept

Your mods, settings and backups are stored in one fixed folder, **separate from the game and from
the program**, so they survive updates and game reinstalls:

```
C:\Users\<you>\AppData\Local\KOC Mod Editor
```

(You normally never need to touch it.)

---

## First steps

1. **Pick your game folder.** At the top, click the game-folder button and select your
   *Knockout City* folder (the one that contains `KnockoutCity.exe`). On Steam it's usually:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\Knockout City - Private Server Edition\KnockoutCity
   ```
   The editor remembers it, so you only do this once.
2. **Choose a category** on the left (for example *Balls (in game)*, *Interface (UI)*,
   *Characters & cosmetics*, *Sounds*…). Use the **search box** to find something by name.
3. **Click a file** to see it in the preview on the right.

![Choosing a category on the left and filtering the file list with the search box.](docs/img/02-filter.png)

---

## Editing a texture (the colours / look)

1. Select a texture (for example a **taunt icon**) — it shows in the preview.
2. Use the editing tools to **recolour / repaint** it, or **replace** it with your own image.
3. Click **SAVE AS MY MOD**: the change goes into **MY MODS** (it is not in the game yet).
4. When you're happy, click **APPLY MODS TO THE GAME**. Start *Knockout City* and enjoy the new look.

Every original file is backed up automatically the first time you change it, so **RESTORE ORIGINAL
GAME** can always bring it back.

![A taunt icon open in the editor: the Original / My mod tabs, the REPLACE WITH PNG and TEXTURE STUDIO buttons, the Related files panel, and APPLY MODS / RESTORE ORIGINAL at the bottom.](docs/img/03-edit.png)

Click **TEXTURE STUDIO…** to recolour and repaint with sliders (Hue, Saturation, Brightness,
Contrast, Tint), swap individual colours, or add text and images on top. The preview updates
**live** as you change things, so you see the result before you save it:

![The Texture Studio open on a taunt icon, showing the colour sliders and the "Replace a colour" tool.](docs/img/04-studio.png)

### Editing in your own image program (Paint.NET, GIMP, Photoshop…)

You don't have to do everything inside the app — you can edit a texture in **any image program you
like** and bring the result straight back in through the buttons:

- **The quick way — REPLACE WITH PNG.** Make or export your image as a **PNG**, then in the editor
  click **REPLACE WITH PNG…** and choose your file. The texture is replaced by your image.
- **The round-trip way — the EXTERNAL tab.** Open the **Texture Studio**, go to the **EXTERNAL** tab,
  click **CHOOSE PROGRAM…** once to pick your editor (Paint.NET, GIMP, Photoshop…), then
  **OPEN IN THE PROGRAM**. Edit the image there and simply **save** it — every time you save, the
  studio **reloads it automatically**, so your changes show up in the app right away. When you're
  happy, click **SAVE AS MY MOD**.

![The Texture Studio EXTERNAL tab: edit the texture in your own image program, and the studio reloads it each time you save.](docs/img/05-external.png)

### Read-only files (on purpose)

Some files are **gameplay logic** (scripts, maps, game rules, animations…). The editor shows them
so you can *read* them, but they are **locked for editing** and marked with a yellow warning,
because changing them could crash the game or make you out of sync on a server. This keeps you safe:
if a file can be edited, it only changes how the game *looks*.

### "Related files" — find what a taunt / item uses

When you select something like a taunt, the **Related files** panel lists the files that belong to
it (its icon textures, its sound bank, etc.), grouped into **textures**, **sounds** and **other**.
Click a row to jump straight to that file — handy to find *which texture* and *which sound* a taunt
is linked to.

*(The **Related files** panel is visible under the preview in the editing screenshot above.)*

### Sounds

For sound banks the editor lists each sound (length, format) and lets you **replace** the ones that
can be replaced with your own audio.

---

## The Mod Hub — share and download mods

The Mod Hub is a small server (run by your server owner) where players share their mod packs, vote
on them, and the most-liked one can become the **server mod** that everyone gets.

Open it with the **MOD HUB** button. Browsing works without signing in; to **download, share or
vote** you need a free account.

### Create your account (one time)

1. In the Mod Hub window, fill in:
   - **Nickname** — any name you like (2–32 characters).
   - **Email** — a real address you can check.
   - **Password** — at least 6 characters.
2. Click **SIGN UP**.
3. You'll get an email with a **6-digit code** (check your **spam** folder too). Type the code into
   the yellow bar in the app and click **CONFIRM**.
4. Done — your account is confirmed and you can share, download and vote.

*(On the sign-in row you'll find the **Nickname**, **Email** and **Password** boxes with the
**SIGN UP** button; after signing up, a yellow bar appears where you type the 6-digit code.)*

After that, just **LOG IN** with your nickname + password. Forgot your password? Click
**Forgot password?** and you'll get a reset link by email. Only you know your password, so no one
else can act under your name.

### Using the Hub

- **Browse** the shared packs; click one to see its details and screenshots.
- **DOWNLOAD TO MY MODS** copies a pack into your own mods, ready to apply.
- **LIKE / DISLIKE** to vote (the most-liked pack can become the server mod).
- **SHARE MY MODS…** uploads your own pack so others can try it. Give it a name, pick which mods to
  include, and (optionally) a preview image.
- **DELETE** removes **your own** pack from the Hub.

![The Mod Hub window: the mods grid, a selected pack with its details, the download / like / dislike buttons and SHARE MY MODS.](docs/img/06-hub.png)

---

## Troubleshooting

| Problem | Fix |
|---|---|
| The game looks wrong after a mod | Open the editor → **RESTORE ORIGINAL GAME**. |
| Still wrong | Steam → *Knockout City* → Properties → Installed Files → **Verify integrity**, or reinstall the game folder. |
| "Windows protected your PC" on launch | Click **More info → Run anyway** (the app isn't signed). |
| The confirmation email didn't arrive | Check **spam**; in the app use **Resend**; make sure the email is typed correctly. |
| "This name is already taken" on sign-up | That nickname already has an account — **LOG IN** instead, or use **Forgot password?**. |
| Can't download / share / vote | You must be **logged in** and your **email confirmed** (yellow bar). |

---

## Good to know

- Mods are applied to **your own copy** of the game. The optional **server mod** is a pack the
  server shares with everyone who connects.
- Nothing you do here is permanent: **RESTORE ORIGINAL GAME**, Steam **Verify**, or a reinstall
  always get you back to a clean game.
- *Knockout City* and its assets belong to their respective owners. This is an unofficial,
  non-commercial fan tool for a private server.
