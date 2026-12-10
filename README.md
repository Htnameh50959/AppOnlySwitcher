# App-Only Alt+Tab

A GNOME Shell extension that makes Alt+Tab switch between **apps only**.

- Every running app appears **once**, as a single icon.
- Under each icon is the **number of open windows**, for example `3 windows`.
- The keyboard only ever selects apps. Tab, the arrow keys and Alt+` never open the list of an app's windows.
- Releasing Alt opens the selected app's **most recent window**.
- The small arrows under apps with several windows are hidden, and window thumbnails no longer pop up on their own.
- Hovering an app with the mouse still shows a preview of each of its windows. Hover or click a preview to pick that window.

Works on GNOME 45, 46, 47 and 48 (Wayland and X11).

## Install

```bash
cd AppOnlySwitcher
./install.sh
```

The script copies `extension.js`, `metadata.json` and `stylesheet.css` to
`~/.local/share/gnome-shell/extensions/app-only-switcher@hemanth/` and enables the extension.

Then load it:

- **Wayland:** log out and back in.
- **X11:** press Alt+F2, type `r` and press Enter.

## Usage

| Keys / action             | What happens                                         |
|---------------------------|------------------------------------------------------|
| Alt+Tab                   | Open the switcher and move to the next app           |
| Alt+Shift+Tab             | Move to the previous app                             |
| Arrow keys (Alt held)     | Move between apps                                    |
| Release Alt               | Open the selected app's most recent window           |
| Hover an app with mouse   | Show a preview of each of that app's windows         |
| Click a window preview    | Open that exact window                               |

Apps from **all workspaces** are listed, as long as GNOME's own setting allows it (the default):

```bash
gsettings get org.gnome.shell.app-switcher current-workspace-only   # should be false
gsettings set org.gnome.shell.app-switcher current-workspace-only false
```

## Turn off / uninstall

```bash
gnome-extensions disable app-only-switcher@hemanth                    # turn off
rm -rf ~/.local/share/gnome-shell/extensions/app-only-switcher@hemanth  # remove
```

Log out and back in afterwards (Wayland).

## Files

| File             | Purpose                                                     |
|------------------|-------------------------------------------------------------|
| `extension.js`   | The extension. Patches GNOME's Alt+Tab app switcher         |
| `stylesheet.css` | Style of the window-count label under each icon             |
| `metadata.json`  | Extension name, UUID and supported GNOME versions           |
| `install.sh`     | Copies the files into place and enables the extension       |

## How it works

The extension patches GNOME Shell's built-in `AppSwitcherPopup` (from `ui/altTab.js`) with
`InjectionManager`, so nothing of GNOME's own is replaced on disk and turning the extension off
restores the stock behaviour.

- `_select` is overridden so keyboard navigation always selects the app, never one of its windows.
  Releasing Alt then activates the app's most recent window.
- `_createThumbnails` and `_timeoutPopupThumbnails` are blocked, so the window thumbnails never appear
  by themselves. They are allowed through only while the mouse is hovering an app.
- When the popup is created, a label with the window count is added under each icon and the arrows are hidden.

## License

GPL-2.0. See [LICENSE](LICENSE).
