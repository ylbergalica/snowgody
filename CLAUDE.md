# Snowgody

A snowfall app for the desktop. The Mac app (Snowgody) is one Swift file, `WinterIsComing.swift`; Windows lives in `windows/`, Linux in `linux/`.

## Someone wants to install or play it

Follow the **Installing with Claude** section of `README.md`. In short:

- Most people just want to play. Install the latest GitHub release (`ylbergalica/snowgody`) into `/Applications`; it needs no Swift or Xcode.
- Check for developer tools with `xcode-select -p` and `swiftc --version`. If they're missing, don't install them: use the release.
- Build from the code only if the person wants to change it and the tools are already there.
- Never set someone up to run it with `build.sh` or from Terminal: that copy stops with Terminal and teammates can't see it.
- Leave the macOS prompts (Open Anyway, local network, Accessibility) to the person, and walk them through them.

## Working on the code (Mac)

- Build the app: `zsh make_app.sh <version>` makes `dist/Snowgody.app` and `dist/Snowgody-mac-v<version>.zip`.
- Install it to test: `pkill -x Snowgody; rm -rf /Applications/Snowgody.app && ditto dist/Snowgody.app /Applications/Snowgody.app && open /Applications/Snowgody.app`
- Quick compile check: `swiftc -O -target arm64-apple-macos12 WinterIsComing.swift -o /tmp/snowtest`
- Keep the bundle id `io.github.yike-shi.winteriscoming`: macOS ties the Accessibility permission to it.
- Teammates find each other over Bonjour (`_winterball._tcp`) on the local network.
