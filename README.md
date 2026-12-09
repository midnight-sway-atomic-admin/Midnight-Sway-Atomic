# Midnight Sway Atomic

A secure and visually austere desktop environment for a fresh install of Fedora Sway Atomic.

![Midnight Sway Atomic desktop showcase](assets/midnight-sway-slideshow.png)

<p align="center">
  <sub><em>The preview slideshow is mostly up-to-date.</em></sub>
</p>

---

## Setup Notes

The rice is stable on Fedora 45.

For the rice to look correct and function as intended, review the following before using it.

### Display scaling

The rice is being built on a **2560×1600** display. Other display sizes have not been tested.

Configure the appropriate scaling settings for your display in:

```text
~/.config/sway/config
```

### Rofi application entries

The Rofi files assume that the Flatpak versions of **Firefox**, **GIMP** and **Showtime** are installed.

Activate the "rofi-apps" bin file:

```bash
chmod u+x ~/.local/bin/rofi-apps &&
swaymsg reload
```

If you use different applications, change the application names in the relevant Rofi files. You may also need to adjust the Rofi width manually so that application titles fit cleanly within the menu.

If you replace Firefox, you also won't be able to use the included Firefox chrome files or the Firefox temporary extensions described below.

---

## Sway and Foot Locking Mechanism

![Locked Foot terminal with a red Waybar padlock and red border](assets/sway-foot-locking-mechanism-preview.png)

After placing the Sway config, Waybar, and bin files in the appropriate places, activate the locking mechanism by running these commands from your Sway session:

```bash
chmod u+x ~/.local/bin/sway-foot-lock &&
  swaymsg reload &&
  pkill -USR2 -u "$UID" -x waybar
```

Click the Waybar padlock or press **Super+Shift+L** to toggle the lock for the focused Foot terminal. **Super+Q** skips locked terminals. A red padlock shows that the terminal is locked, and a thin red border appears while it has focus.

---

## Firefox Setup

### Firefox extensions

Install the included Firefox .xpi extensions:

- **Speed Dial**
- **YouTube Speed Controller**

They are intended to be used with the rice. Without the Speed Dial extension, a new Firefox tab will fall back to Firefox's own new-tab content.

The number of Speed Dial cells can be changed in the archived extension files:

In `newtab.js`, change:

```js
const TOTAL_CELLS = 60;
```

In `style.css`, scroll to:

```css
grid-template-columns
grid-template-rows
```

and change the default values of `12` and `5` to the dimensions you want.

The default layout is **60 cells (12×5)**.

### Arrows or Circles for YouTube

In `youtube.css` you have the option at the top of the file to select either circle or arrow replacements for YouTube's thumbs-up-down buttons; arrows are the default.

Disable **Inline playback** in [YouTube's playback settings](https://www.youtube.com/account_playback) to prevent hover previews from interfering with front-page video-card highlighting and clicking.

### Recommended extensions

Install:

- Privacy Badger
- uBlock Origin
- NoScript

The rice is being built with Ublock's setting enabled for blocking remote fonts. Also, in Firefox, go to Settings > Accessibility > Fonts > Advanced settings, and uncheck the box allowing websites to set their own fonts.

I also recommend setting Firefox and Ublock to dark mode, with (1) `Alt+U` invoking Ublock's popup, (2) `Alt+X` invoking Ublock's zapper mode, and (3) `Alt+N` for NoScript to invoke the current page's permissions.

### user.js

Install the included `user.js`.

Among other things, it:

- removes the **"This time search with"** control from the left side of the URL bar;
- aggressively suppresses Firefox tooltips except those for tabs;
- enables CSS styling used by the rice;
- applies other Firefox preferences needed by the configuration.

### Shortcuts

In **Settings → Search**, disable all default **Search Shortcuts**, then create your own with short keywords.

For example, using `yt` as the keyword for YouTube lets you type:

```text
yt [your query]
```

and press `Enter`, rather than opening the search-shortcuts interface and selecting YouTube manually.

Set the shortcut URL to:

```text
https://www.youtube.com/results?search_query=%s
```

Other useful shortcut URLs:

"mw":
```text
https://www.merriam-webster.com/dictionary/%s
```
"wk":
```text
https://en.wikipedia.org/w/index.php?search=%s
```
"go":
```text
https://www.google.com/search?q=%s
```

### Bookmarks sidebar

Store your main bookmarks under Firefox's default **Bookmarks Toolbar** folder.

The included `userChrome.css` hides—but does not remove—the sidebar labels:

- Bookmarks Toolbar
- Bookmarks Menu
- Other Bookmarks

When your bookmarks are stored under **Bookmarks Toolbar**, they therefore appear cleanly when you press `Ctrl+B`.

Use `Ctrl+B` to open the left-side bookmarks sidebar. The rice does not provide a sidebar button, and the horizontal bookmarks toolbar itself is hidden.

Use `Ctrl+D` to bookmark the current page. The URL-bar bookmark button is removed.

### Popup positioning

The **Add Bookmark** and **Trust** popups have manual positioning controls in `userChrome.css`.

On the display used to build this rice, their top-left corners are positioned to overlap exactly so that both popups open in the same area.

You will probably need to adjust those values for a different display size or scaling configuration.

### Right-click menus

Most Firefox right-click menus have been disabled because the rice assumes keyboard-driven operation where practical.

For example, after selecting text, `Ctrl+C` copies it directly; an additional **Copy** entry in a context menu is usually unnecessary.

### Saving a Linked File Without Right-Click Menus

To save a linked file entirely from the keyboard:

1. Press `Tab` until the file link is focused.
   - Use `Shift + Tab` if you move past it.
2. Press `Alt + Enter` to save the linked file without opening or activating it.

This assumes `browser.altClickSave` is already enabled in `user.js`.

### Finishing touches

Various Firefox UI elements need to be manually removed by you by right-clicking and removing them, and by dragging them off the UI via the Customize Toolbar menu.

---

## Thunar Setup

### File highlight

In Thunar:

1. Press `Ctrl+M`.
2. Open **View**.
3. Enable **Show File Highlight**.

This is now recommended. The included `gtk.css` contains color controls for the highlight.

### Avoid tabs and split view

Do not use Thunar's new-tab feature (`Ctrl+T`) with this setup.

If you need two separate file-manager areas, open a second Thunar window with `Ctrl+N`.

It is also recommended that you clear the shortcuts for:

- **New Tab** (`Ctrl+T`)
- **Split View**

This prevents accidental tab creation or pane splitting.

---

## Display Brightness

A display capable of at least **400 nits**, and preferably around **500 nits**, is recommended.

The theme is intentionally dark and may be uncomfortable or difficult to use on substantially dimmer displays.

---

## Dunst Timer Commands

The included `.bashrc` contains a small Dunst timer-notification script.

Timers can be entered as compact durations. For example:

```text
1d23h59m
```

sets a timer for **1 day, 23 hours, and 59 minutes**.

A note can be attached:

```text
1d23h59m "This is my note!"
```

Quotation marks are required only when the note contains spaces.

Current limits:

- minutes alone: `1m` through `59m`;
- hours alone: `1h` through `23h`;
- maximum duration: `9d23h59m`;
- minimum duration: `1m`.

---

## Development Status

The files are being refined gradually. Thus the preview slideshow may not always be up-to-date.

The aim is to fix, or deliberately abandon after investigation, the issues listed in:

```text
problems-to-be-fixed.txt
```

---

## AI Use

AI has been, and will continue to be, used extensively in creating and maintaining this rice.

---

## Support

This rice is free to use, and always will be. I don't like to distro-hop—Fedora Sway Atomic will be my daily driver for the foreseeable future—and I don't like to rice. I rice out of necessity, since I dislike the default appearance of virtually every operating system I've used.

So if you've found this rice useful and would like to help support its continued maintenance and improvement, even tiny donations are deeply appreciated. They help cover the costs of AI tools used for development, testing, troubleshooting, and keeping the rice current.

- [Buy me a coffee on Ko-fi](https://ko-fi.com/midnightswayatomic)

---

## Credits

Thanks to [Visax](https://unsplash.com/@visaxslr) for the abstract designs repurposed here as wallpapers, and to [Andrew Hughes](https://unsplash.com/@hughesy) for the moon photograph used as another wallpaper.
