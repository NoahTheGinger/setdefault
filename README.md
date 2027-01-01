# setdefault

Make one app the default for many file types at once on macOS.

Installing Xcode can take over dozens of file types, and Finder only lets you change them back one at a time. This changes them all with one command:

```sh
setdefault "/System/Applications/TextEdit.app" txt md json yaml rs go noext
```

```
no extension opens in TextEdit.app
.go opens in TextEdit.app
.json opens in TextEdit.app
...
```

It also covers two cases that macOS's own calls refuse with error `-50`:

- extensions that no installed app declares, such as `.rs` or `.jsonc` on many Macs
- files with no extension, such as `.gitignore`, `.env` and `Dockerfile` (use the word `noext`)

## Install

You need the Xcode Command Line Tools (`xcode-select --install`), which include Python 3.

Tested on macOS 27.3.1 (Apple silicon, M5 Pro).

1. Clone or download this repo into any folder you like.
2. Open that folder in Terminal and run:

   ```sh
   chmod +x setdefault
   echo "export PATH=\"$PWD:\$PATH\"" >> ~/.zshrc
   ```

   This lets the script run and adds the folder to your `PATH`.
3. Open a new Terminal tab. `setdefault` now works from anywhere.

If you move the folder later, update its path in `~/.zshrc`.

## How it works

1. It asks macOS for the type of each extension you list.
2. It writes your choices to the Launch Services settings file, which is where Finder's **Change All** choices are stored.
3. It restarts `lsd`, the process that reads that file.
4. It asks macOS which app now opens each type and prints the answer. The exit code is 1 if any type didn't change.

Because it doesn't go through the usual calls, macOS 26.4 and later doesn't ask you to confirm each type.

## Good to know

- Apple doesn't document this settings file, so a macOS update could break this or reset your choices.
- `noext` also covers files macOS can't identify, including ones that aren't text. Programs you run in Terminal have their own type and aren't affected.
- A newly installed app can claim a type again. Run the command again if that happens.
- It only affects your own user account.

## Undo

The first run saves your original settings to `~/file-defaults-backup.plist`. To go back to them:

```sh
defaults import com.apple.LaunchServices/com.apple.launchservices.secure ~/file-defaults-backup.plist
killall lsd
```

This also undoes any default apps you changed after that first run.

## Credits

The approach comes from reading [dutix](https://github.com/jackchuka/dutix), [OpenWithPanel](https://github.com/zhaojiannet/openwithpanel) and [doMyDuti](https://github.com/tsdevau/doMyDuti). If you'd rather stick to the calls Apple supports, use [duti](https://github.com/moretension/duti).

## License

[MIT](LICENSE)
