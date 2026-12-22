# macOS setup

You are setting up this Mac for its owner. Work through the steps below in order.

- Check what is already done first, and skip it.
- Give the user anything that needs their password, a sign-in, a permission dialog or a hardware key. Never ask for a password or code in chat.
- Ask before installing anything under Optional.
- At the end, list what is done, what was skipped, and what is left for the user.

## 0. Before you start

1. Find out which kind of Mac this is with `system_profiler SPHardwareDataType`. A MacBook is a laptop; anything else is a desktop.
2. Install [Homebrew](https://brew.sh) if `brew` is missing. Its installer asks for a password, so the user runs it.
3. Run `brew install gh`, then have the user run `gh auth login`. The `team-mirae` steps need it.

## 1. Desktop only (Mac mini, Mac Studio, etc.)

### Turn off sleep

Keep `caffeinate` running from login. The display can still sleep.

```sh
plist=~/Library/LaunchAgents/com.user.caffeinate.plist
mkdir -p ~/Library/LaunchAgents
plutil -create xml1 "$plist"
plutil -insert Label -string com.user.caffeinate "$plist"
plutil -insert ProgramArguments -json '["/usr/bin/caffeinate","-s","-i"]' "$plist"
plutil -insert RunAtLoad -bool true "$plist"
plutil -insert KeepAlive -bool true "$plist"
launchctl bootstrap "gui/$(id -u)" "$plist"
```

Check it with `pmset -g assertions | grep caffeinate`.

### UPS

Only if `pmset -g batt` lists a UPS. This shuts the Mac down at 25% battery, after 15 minutes on battery, or with 5 minutes left, whichever comes first:

```sh
sudo pmset -u haltlevel 25 haltafter 15 haltremain 5
```

Check it with `pmset -g ups`.

## 2. Laptop only (MacBook)

Nothing yet.

## 3. Every Mac

### Cycle windows of the same app with ⌥Tab

```sh
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 27 '<dict><key>enabled</key><true/><key>value</key><dict><key>type</key><string>standard</string><key>parameters</key><array><integer>65535</integer><integer>48</integer><integer>524288</integer></array></dict></dict>'
/System/Library/PrivateFrameworks/SystemAdministration.framework/Resources/activateSettings -u
```

If ⌥Tab doesn't work yet, log out and in. The setting is System Settings → Keyboard → Keyboard Shortcuts → Keyboard → Move focus to next window.

### Apps

```sh
brew install --cask karabiner-elements yubico-authenticator signal discord google-chrome claude transmit visual-studio-code docker-desktop vlc
```

- `claude` is Claude Desktop, and `transmit` is Transmit 5.
- VLC must be the Apple silicon build: `lipo -archs /Applications/VLC.app/Contents/MacOS/VLC` should print `arm64`.
- If the `claude` command is missing, install Claude Code with `curl -fsSL https://claude.ai/install.sh | bash`.

### Karabiner-Elements: JIS virtual keyboard

1. Open Karabiner-Elements and have the user allow everything it asks for.
2. Set the virtual keyboard to JIS, in its settings under Virtual Keyboard or with:

```sh
f=~/.config/karabiner/karabiner.json
jq '(.profiles[] | select(.selected) | .virtual_hid_keyboard.keyboard_type_v2) = "jis"' "$f" > "$f.new" && mv "$f.new" "$f"
```

If that file doesn't exist yet, use the settings window.

### Team Mirae tools

Each repo's own docs win over what is written here.

- [`team-mirae/bada`](https://github.com/team-mirae/bada), input method. Follow the release install in `harness/mac/README.md`. The user then logs out and in, and adds bada under Input Sources.
- [`team-mirae/subspace`](https://github.com/team-mirae/subspace), mesh VPN. The repo is private. Follow the macOS part of "Enroll nodes" in `docs/setup.md`. Ask the user for the binary, server, tranche and node name; they approve the enrollment themselves.
- [`team-mirae/zenteru`](https://github.com/team-mirae/zenteru), terminal:

  ```sh
  curl -fsSL https://raw.githubusercontent.com/team-mirae/zenteru/main/install.sh | sh
  ```

- [`team-mirae/zencode`](https://github.com/team-mirae/zencode), text editor:

  ```sh
  curl -fsSL https://raw.githubusercontent.com/team-mirae/zencode/main/install.sh | sh
  ```

Make sure `~/.local/bin` is on `PATH`.

### YouTube Music as an app

The user opens <https://music.youtube.com> in Chrome, then chooses ⋮ → Cast, save, and share → Install page as app.

## 4. Optional

Ask the user which of these they want.

- EVE Online: `brew install --cask eve-online`
- Slack: `brew install --cask slack`
- Terraform as an app: open <https://teammirae.com/terraform> in Chrome, sign in, and install it the same way as YouTube Music.
- PIN-less OTP: make Yubico Authenticator show the TOTP codes as soon as the YubiKey is plugged in. The user plugs in the key, opens Accounts, enters the key's OATH password and ticks **Remember password** before unlocking. To check, unplug the key and plug it back in: the codes should appear with no prompt. If it never asks for a password, there is nothing to do.
