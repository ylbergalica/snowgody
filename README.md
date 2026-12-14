# ❄︎ Snowgody ❄︎

A little snowfall for your desktop, on Mac, Windows and Linux ☃️

Snow drifts down and settles on your windows, the Dock and the taskbar. Roll it into snowballs, stack them into a snowman, throw them at your teammates, and let Santa fly gifts across their screens.

The Mac app is called **Snowgody**. The Windows and Linux versions still go by their old name, **WinterIsComing**.

<!-- ![demo](docs/demo.gif) -->

**Which part of this page is for you?**

- 🎄 **You just want to play** → [Install it on your Mac](#-install-it-on-your-mac). No coding, no Terminal, nothing to install first.
- 🤖 **You're asking Claude (or another AI assistant) to install it for you** → send it to [Installing with Claude](#-installing-with-claude).
- 🛠️ **You want to change the code** → [For developers](#-for-developers).

## 🎁 Install it on your Mac

You don't need Swift, Xcode or any developer tools. Snowgody runs on macOS 12 or newer, on any Mac.

1. **Download** the newest version: open the [latest release](https://github.com/ylbergalica/snowgody/releases/latest) and click **Snowgody-mac-v…zip** under **Assets** (not the "Source code" ones).
2. **Unzip** it by double-clicking it in your Downloads folder.
3. **Drag Snowgody into your Applications folder**, and open it from there, like any other app.
4. **The first time**, your Mac may block it, because the app isn't from the App Store: click **Done**, go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. You only do this once.
5. **When it asks to "find devices on your local network", click Allow.** This is how teammates on the same Wi-Fi find each other for gifts and snowball fights. Without it, nobody can see you.
6. **Follow the "Snow on the Dock" helper** that pops up, so snow lands on your Dock instead of behind it (more about this [below](#-snow-falling-behind-the-dock)).
7. **Set your name** under **❄︎ → Team Fun → Your Name**, so your gifts say who they're from.

That's it. From now on, open Snowgody from Applications whenever you like, and look for the ❄︎ in your menu bar.

**Had the old WinterIsComing app?** Quit it (❄︎ → Quit), drag it from Applications to the Trash, and install Snowgody as above.

**Getting a new version** works the same way: quit Snowgody, download the latest release, and drag the new app into Applications to replace the old one.

**Windows** (beta): download [WinterIsComing-windows-v0.1-beta.zip](https://github.com/yike-shi/WINTER_IS_COMING/releases/tag/windows-v0.1), unzip it and open `WinterIsComing.exe`. If Windows stops it, click **More info → Run anyway**.

**Linux** (beta): see [Linux version](#-linux-version-beta) below.

The app never connects to the internet. It only talks to your teammates' computers on your own network, and all of its code is right here 💙

## ✨ What you can do

- **Watch it snow**: flakes drift down in three soft layers and pile up on your windows
- **Drag a window**: the snow on top slides right off
- **Roll a snowball**: move your mouse sideways over the snow, no clicking needed
- **Push it**: roll one snowball into another and give it a nudge
- **Carry it**: hold the left mouse button on a snowball and take it anywhere
- **Build a snowman**: stack three snowballs, and he gets a carrot nose, a scarf and a name ⛄ Click him and he'll have something to say about it
- **Throw snowballs at a teammate**: pick them under **❄︎ → Team Fun → Throw Snowballs At**, then fling a snowball hard
- **Hang fairy lights**: turn them on and watch them swing into place
- **Listen to Christmas music** (Mac): an upbeat medley of Jingle Bells, Deck the Halls and We Wish You a Merry Christmas, with sleigh bells and chimes
- **Send a gift** (Mac): pick a teammate under **❄︎ → Send a Gift To**, choose a present, the wrapping paper and a note, and Santa's sleigh flies across their screen and drops it by parachute. They click it to open it and can send a thank-you back, which Rudolph delivers. Pick **Yourself** to preview it
- **Be a Secret Santa** (Mac): tick it when sending a gift and your name stays secret until Christmas Day, when a sleigh flies by to reveal who it was
- **Send a sleigh message** (Mac): **❄︎ → Sleigh Message to Everyone** flies your message across every teammate's screen on a banner behind Santa's sleigh
- **Pick a mood** (Mac): **🎄 Full Christmas** turns everything on, **☕️ Cozy & Quiet** keeps the snow and lights but drops the music and frost, and **💼 Work Mode** lets the snow just fall, with nothing piling up, no music and no snowballs from teammates (gifts still arrive). Single switches live under **❄︎ → Customize**

Everything lives in the ❄︎ menu: in the menu bar on Mac, in the system tray on Windows (click **^** if you don't see it). **❄︎ → How to Play** shows all the tricks.

## 🧰 Snow falling behind the Dock?

To put snow, snowballs and gifts on top of the Dock, the Mac app needs to know where the Dock is, and macOS only tells apps that have **Accessibility** permission. Until it has it, Snowgody guesses, so things can sit a little past the Dock's ends.

When the permission is missing, Snowgody opens a small helper at startup, and a **⚠️ Snow Falling Behind the Dock? Fix It…** line sits at the top of the ❄︎ menu. Click **Turn It On**, then:

1. In the list that opens, switch on **Snowgody**. It's under **System Settings → Privacy & Security → Accessibility**, which newer macOS calls **Device Control and Data Access**.
2. Not in the list? Click **+** and choose **Applications → Snowgody**.
3. Already switched on, or listed as **WinterIsComing** (the app's old name)? macOS has forgotten it. Select it, click **–**, then add Snowgody again with **+**.

The helper turns green and a little confetti goes off on your Dock the moment it works. Snowgody only reads where the Dock is and how big it is.

## 👋 Teammates can't see you?

If you're missing from everyone's **Throw Snowballs At** or **Send a Gift To** list:

- **Open Snowgody from Applications**, not from Terminal. A copy started from Terminal stops when Terminal closes, and often can't be seen on the network.
- **Allow the local network**: **System Settings → Privacy & Security → Local Network**, and switch on **Snowgody**.
- **Be on the same Wi-Fi** as your teammates. Guest networks and VPNs can hide you from each other.
- **Use the latest version** (see above). Older versions can't receive gifts.

## 🤖 Installing with Claude

> This section is written for Claude or another AI assistant that's installing Snowgody for someone. People can skip it.

**Default to the ready-made app.** Most people asking for Snowgody just want to play. Install the release, and only build from the code if the person says they want to change the code *and* the developer tools are already there.

**1. Check the computer**

```sh
sw_vers -productVersion              # needs macOS 12 or newer
xcode-select -p 2>/dev/null && swiftc --version 2>/dev/null | head -1   # developer tools?
```

- No developer tools (the second line prints nothing): this person isn't set up as a developer. Use the release. Don't run `xcode-select --install`; it's a large download nobody needs just to play.
- Developer tools present: still use the release, unless the person asked to work on the code. Then follow [For developers](#-for-developers).
- Not a Mac: for Windows, point them to the Windows zip above; for Linux, follow the Linux section.

**2. Install the latest release** (no Swift needed)

```sh
# Quit any running copy, including the old WinterIsComing
osascript -e 'quit app "Snowgody"' 2>/dev/null; pkill -x Snowgody; pkill -x WinterIsComing; true

# Download the newest Mac zip from the latest release and unpack it
cd "$(mktemp -d)"
url=$(curl -fsSL https://api.github.com/repos/ylbergalica/snowgody/releases/latest | grep -o 'https://[^"]*-mac-[^"]*\.zip' | head -1)
curl -fsSL -o Snowgody.zip "$url"
ditto -x -k Snowgody.zip .

# Put it in Applications (replacing an older Snowgody) and open it
rm -rf /Applications/Snowgody.app
ditto Snowgody.app /Applications/Snowgody.app
open /Applications/Snowgody.app
```

If `/Applications/WinterIsComing.app` exists, ask the person before removing it, then move it to the Trash rather than deleting it.

**3. Check it worked**

```sh
defaults read /Applications/Snowgody.app/Contents/Info CFBundleShortVersionString   # the release's version
pgrep -x Snowgody                                                                    # it's running
```

**4. Hand over to the person.** Some steps only they can do, because macOS asks them directly. Walk them through:

1. If macOS blocks the app: **System Settings → Privacy & Security → Open Anyway**.
2. Click **Allow** when asked to find devices on the local network.
3. Follow the Snow on the Dock helper to switch on Snowgody under Accessibility.
4. Set their name under **❄︎ → Team Fun → Your Name**.

Don't change privacy or security settings on their behalf, and don't run the app from Terminal or with `build.sh` for everyday use: a copy started that way stops with Terminal and can't be seen by teammates.

## 🔧 For developers

**Mac** (needs `swiftc`: run `xcode-select --install` if `swiftc --version` doesn't work)

```sh
git clone https://github.com/ylbergalica/snowgody.git
cd snowgody
zsh make_app.sh 1.3     # builds dist/Snowgody.app, plus a zip for a release
```

Then install the app you built, just like a downloaded one:

```sh
pkill -x Snowgody; rm -rf /Applications/Snowgody.app && ditto dist/Snowgody.app /Applications/Snowgody.app && open /Applications/Snowgody.app
```

`zsh build.sh` builds and runs a quick test copy straight from Terminal. It's handy while you work on the code, but it isn't the real app: it stops when Terminal closes, and macOS gives its permissions to Terminal instead of Snowgody.

Everything is in one file, `WinterIsComing.swift`. To publish a new version, run `make_app.sh` with the new version number and attach the zip to a GitHub release.

**Windows** (needs the [.NET 8 SDK](https://dotnet.microsoft.com/download))

```sh
cd snowgody/windows
dotnet run -c Release
```

## 🐧 Linux version (beta)

Snow falls on your desktop and piles up on your windows and along the bottom of the screen, and dragging a window still sends it sliding off. Snowballs, snowmen and fairy lights aren't here yet.

It works best on **X11**. On Wayland the snow still falls, but it can't see your windows, so it won't pile up on them.

**1. Install what it needs**

```sh
# Ubuntu / Debian
sudo apt install python3 python3-gi python3-gi-cairo gir1.2-gtk-3.0 python3-xlib

# Fedora
sudo dnf install python3 python3-gobject python3-cairo gtk3 python3-xlib

# Arch
sudo pacman -S python gtk3 python-gobject python-cairo python-xlib
```

**2. Run it** from the project folder

```sh
python3 linux/winter_snow/main.py --snow medium
```

There's no tray icon on Linux. Instead, a small control window lets you pause, change the amount of snow, clear it or quit, and so do the keys `p`, `1` `2` `3`, `c` and `q`.

Something looks off? `python3 linux/winter_snow/main.py --diagnose` checks your setup without opening a window.

The Linux version was made by [@YuvrajVerma09arch](https://github.com/YuvrajVerma09arch) in [#12](https://github.com/yike-shi/WINTER_IS_COMING/pull/12). Thank you for bringing the snow to Linux 🐧💙

## 🎨 Make it yours

Every setting lives at the top of `WinterIsComing.swift` and `windows/Program.cs`: how much snow falls, how fast, how big a snowball can grow. Change a number, then rebuild with `make_app.sh`.

## 💙 License

[MIT](LICENSE) · Made with 💙 and a little help from Claude
