# Better Volume Mixer

![Users](.github/badges/users.svg)

[Official Windhawk mod repository](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/better-volume-mixer.wh.cpp)

[Official Windhawk mod website](https://windhawk.net/mods/better-volume-mixer)

A compact volume mixer for Windows 11. Change master volume, each app's volume
and the playback device from the system tray.

![Better Volume Mixer demo](https://raw.githubusercontent.com/0Allu/better-volume-mixer/main/assets/better-volume-mixer.png)

Click the speaker icon in the system tray to open or close the mixer. If it is
hidden, open the tray overflow menu and drag the icon onto the taskbar.

## Features

* Master and per-app volume controls
* Quick playback device switching, with an option to switch the communication
  device too
* Mute buttons and middle-click mute, or click an app's icon to mute it
* Optional alert sound when you change the volume
* Muted master-volume indicator in the mixer
* Tray icon that shows the master volume level
* Optionally show the volume percentage as the tray icon, with adjustable size
* Use your own .ico, .svg or image file as the tray icon, or a folder with one for each volume level
* Middle-click the tray icon to toggle master mute
* Scroll over the tray icon to change master volume
* Mouse-wheel volume adjustment
* Exact volume entry
* Keyboard controls
* Pin apps to the top of the mixer
* Right-click an app to copy its process name or hide it temporarily
* Open the classic Sound control panel from the tray menu
* Custom app names and default volumes
* Hide selected applications
* Full-name tooltips for shortened app and device names
* Compact mode
* Light, dark, and system themes
* Optional accent-colored background that matches the taskbar
* Windows 11 and Windows 10 visual styles
* Background transparency, blur, and animations
* Configurable apps per page

Temporary hides last until the mod restarts. To undo them sooner, right-click
the tray icon and choose **Restore temporarily hidden sources**. Hiding a source
does not mute it.

You can change most of the mixer's look and behavior in the mod settings.

Some features might not work while an elevated (administrator) program has the
focus.

## Custom tray icons

Set **Custom tray icon** to a single file to always show that icon, or to a
folder to change the icon with the volume. In a folder, name the files after the
levels they are for:

* `muted`
* `zero`: 0%
* `low`: 1 to 32%
* `medium`: 33 to 65%
* `high`: 66% and up

For example, `low.ico` or `low.svg`. You don't need all of them. If a level has
no icon, the closest one is used, and without `muted` the default mute icon
shows. Save the settings again after changing the files.

## Dismissal behavior

If the mixer closes prematurely over fullscreen applications, turn off
**Close when focus is lost** and enable **Close on outside click** and
**Close on app switch** in the mod settings. These independent options
allow dismissal without requiring successful initial foreground activation.
App-switch dismissal waits for the opening transition to settle. Native
context menus retain their normal dismissal behavior. Existing installations
may need to update their saved settings.

## Hide the Windows volume icon

To avoid having two volume icons, install
[Taskbar tray system icon tweaks](https://windhawk.net/mods/taskbar-tray-system-icon-tweaks)
and enable **Hide volume icon** in its settings.
