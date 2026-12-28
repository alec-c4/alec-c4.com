---
title: 'macOS setup for hackers and power users (Golden Gate edition) #1'
description: 'My macOS 27 setup for developers: system settings, Finder, shortcuts, security and everyday apps.'
pubDate: 2026-12-28
slug: 2026-12-28-macos-golden-gate-for-hackers
tags: ['Apple', 'macOS']
series:
  id: 'macos-golden-gate-for-hackers'
  order: 1
---

Two years ago I wrote a couple of articles about turning a fresh installation of macOS Sequoia into a developer's workstation. Since then I've changed Macs, shells, terminals and a fair amount of software. Time for an update.

This time my reference machine is a MacBook Pro with an M5 Pro and 48 GB of unified memory, running macOS Golden Gate 27.3.1. The idea hasn't changed: make the computer comfortable to use, then make the setup easy to reproduce.

You can follow this guide on other Apple silicon Macs, too. You don't need my exact hardware or my entire collection of apps. Some suggestions are personal preferences, others are things I'd recommend on any fresh Mac.

The old [Sequoia guide](/posts/2024-09-22-macos-sequoia-for-hackers) is still available if you're running macOS 15.

## What changed since my Sequoia setup

- **Dock** – still tiny, but no longer hidden.
- **Three-finger drag** – off. I recommended it in 2024.
- **Launchpad** – gone from macOS, so Spotlight does the job.
- **Terminal** – Warp and Zsh are out, Ghostty and Fish are in. More on that in part 2.
- **New in Golden Gate** – the Liquid Glass slider, vertical tabs in Safari and a single setting for excluding apps from Siri.

## Before we start

I recommend a clean installation. A major release is a good excuse to get rid of the junk you've accumulated, and with your setup described in a Brewfile and dotfiles (see part 2), getting back to work doesn't take long.

Make a backup first and check that you can actually restore files from it. [Apple's upgrade guide](https://support.apple.com/en-us/127455) explains the supported hardware and installation process. Once you're on Golden Gate, go to **System Settings → General → Transfer or Reset → Erase All Content and Settings** to start fresh. This deletes all your data, so don't skip the backup.

If you can't afford to start from scratch, upgrade in place, or use Migration Assistant when moving to a new Mac.

To check your current macOS release and architecture:

```sh
sw_vers
uname -m
```

The latter should return `arm64` on Apple silicon in a native terminal. If it returns `x86_64`, check whether the terminal is running under Rosetta.

Golden Gate brings a refined Liquid Glass design, Siri AI, and changes to Spotlight and Safari. Check [Apple's release notes](https://support.apple.com/en-us/127257) for details. Availability depends on region, language and hardware.

## System settings

### Appearance, menu bar and Control Center

I'm a fan of a tidy menu bar, especially on a MacBook. All those little icons have a habit of reproducing when you're not looking.

Start in **System Settings → Appearance** and pick the mode that works best with your display. Golden Gate also has a slider for Liquid Glass, from clear to fully tinted. I moved it all the way to the tinted end: text is easier to read that way. If that's still not enough, there's Reduce transparency in Accessibility → Display.

![Appearance settings with the Liquid Glass slider at the tinted end](./appearance-01.png)

The same from the terminal, where 1 is fully tinted. Log out and back in to see the change everywhere:

```sh
defaults write NSGlobalDomain NSGlassTintAmount -float 1
```

In **System Settings → Menu Bar**, keep only the things that provide useful information. I always show Wi-Fi, while Focus, Screen Mirroring, Display and Sound appear only when they're active. Bluetooth and AirDrop are off, and so is the built-in battery icon: [BatFi](https://micropixels.software/batfi/) shows the charge instead. Everything else can stay in Control Center or its own application.

![Menu Bar settings with Wi-Fi enabled and Focus, Screen Mirroring, Display and Sound shown when active](./menu-bar-01.png)

I barely touch the default notification settings. If an app gets too chatty, turn off its banners and sounds in **System Settings → Notifications**. A beautiful workspace isn't much use if the only thing you see all day is notifications.

To mute the startup sound, use **System Settings → Sound** or run:

```sh
sudo nvram StartupMute=%01
```

### Dock and desktop

In 2024 I recommended a tiny, automatically hidden Dock. My current Dock is still tiny (16 points in its preferences), with magnification enabled, but I keep it visible. Turns out that a small Dock is an acceptable price to pay for not hunting for it.

Go to **System Settings → Desktop & Dock**:

- Set the Dock size to small and enable magnification.
- Enable **Minimize windows into application icon**.
- Choose whether to hide the Dock automatically. I currently don't.
- Enable grouping of windows by application in Mission Control.
- Prefer tabs to new windows, where supported.

![Dock settings with the smallest size, magnification on and automatic hiding off](./dock-01.png)

I also hide icons for internal disks on the desktop while leaving external disks and removable media visible. If you regularly use the desktop as a temporary landing zone, right-click it and enable **Use Stacks**. Drag Downloads to the right-hand section of the Dock if you like quick access in a grid or stack.

Here are a few of my preferences expressed as commands. They are optional; you can do the same in System Settings.

```sh
defaults write com.apple.dock tilesize -int 16
defaults write com.apple.dock magnification -bool true
defaults write com.apple.dock autohide -bool false
defaults write com.apple.dock minimize-to-application -bool true
defaults write com.apple.dock expose-group-apps -bool true
defaults write NSGlobalDomain AppleWindowTabbingMode -string always

# Desktop icons: hide internal disks, show external disks and removable media
defaults write com.apple.finder ShowHardDrivesOnDesktop -bool false
defaults write com.apple.finder ShowExternalHardDrivesOnDesktop -bool true
defaults write com.apple.finder ShowRemovableMediaOnDesktop -bool true

killall Dock Finder
```

This restarts the Dock and Finder. Apps that are already open need a restart to pick up the tabs preference. Underlying preference keys can change between macOS releases, so don't fight the OS if a key stops working; use the UI.

### Windows, displays and shortcuts

A MacBook connected to a monitor and the same MacBook on your lap are two different workspaces. Set the scaling for each display under **System Settings → Displays**. More pixels aren't always better if you have to squint at everything.

macOS has native window tiling. Drag a window to an edge, or use the green window button to choose a layout. Under Desktop & Dock you can adjust the tiling behaviour. For keyboard-driven workflows, a dedicated window manager can still make sense, but try the built-in tools first.

![Windows and Mission Control settings with tabs always preferred, tiled window margins off and windows grouped by application](./windows-01.png)

I turn off the margins around tiled windows, since I'd rather give that space to the windows:

```sh
defaults write com.apple.WindowManager EnableTiledWindowMargins -bool false
```

A few shortcuts to remember:

- **Cmd+Tab** – switch applications.
- **Cmd+grave accent** – switch windows of the same application (the key depends on your keyboard layout).
- **Cmd+Space** – Spotlight, unless you've remapped it.
- **Cmd+Shift+4** – capture a region of the screen.
- **Cmd+Shift+5** – screenshot and recording controls.
- **Cmd+Option+Esc** – force quit an unresponsive app.

The old guide included a section on Launchpad. It's gone from Golden Gate, with the Apps app in its place. I'd start with Spotlight and its app search instead of spending time arranging another grid of icons. Try it for applications, files, calculations and quick actions.

### Trackpad and keyboard

Open **System Settings → Trackpad**. My current preferences include tap to click and secondary click. I keep App Exposé enabled and use Mission Control.

```sh
# Tap to click: built-in and Bluetooth trackpads
defaults write com.apple.AppleMultitouchTrackpad Clicking -bool true
defaults write com.apple.driver.AppleBluetoothMultitouch.trackpad Clicking -bool true
defaults -currentHost write NSGlobalDomain com.apple.mouse.tapBehavior -int 1

# App Exposé gesture
defaults write com.apple.dock showAppExposeGestureEnabled -bool true
killall Dock
```

Log out and back in if the trackpad doesn't pick up the change.

Three-finger dragging is available under Accessibility → Pointer Control → Trackpad Options, but unlike my 2024 setup I don't currently have it turned on. If you prefer it to pressing and dragging, enable it there.

Resolve clashes between system and application shortcuts before you discover them in the middle of a live demo.

### Finder

Finder is one of the first apps I configure. Here's the part of my setup that hasn't changed much in two years:

- Show all filename extensions (Finder → Settings → Advanced).
- Remove items from the Trash after 30 days (same place).
- Use List view for working directories.
- Show the path bar and status bar (Finder → View).
- Add frequently used locations to the sidebar. Your home folder, Downloads and a development directory are useful candidates.

![Finder advanced settings with all filename extensions shown and old items removed from the Trash](./finder-01.png)

The first four preferences are enabled on my current machine. For a fresh installation you can set them from the terminal:

```sh
defaults write NSGlobalDomain AppleShowAllExtensions -bool true
defaults write com.apple.finder FXRemoveOldTrashItems -bool true
defaults write com.apple.finder ShowPathbar -bool true
defaults write com.apple.finder ShowStatusBar -bool true
defaults write com.apple.finder FXPreferredViewStyle -string Nlsv
killall Finder
```

Use **Cmd+Shift+G** to jump to a path and **Cmd+Shift+.** to toggle hidden files. You'll probably need both as soon as you start working with dotfiles.

I also have [ForkLift](https://binarynights.com/) for the jobs where a dual-pane file manager and remote file access make more sense.

### Browsers, Mail and Notes

Safari is worth configuring even if you spend most of your development time in Firefox or Chrome. In Safari → Settings → Advanced, enable web developer features and, if you prefer to see it, the full website address. In the General tab, disable automatic opening of downloaded files.

Golden Gate can group tabs into topics automatically, and 27.3 added vertical tabs. Use what helps you; the browser doesn't have to be your second operating system.

One trick from the old guide is still with me. Cmd+Q sits right next to Cmd+W, so it's easy to quit the browser by accident. To prevent that, give Quit another hotkey:

1. Go to **System Settings → Keyboard → Keyboard Shortcuts → App Shortcuts** and click "+".
2. Choose Safari and enter `Quit Safari` as the menu title. It has to match the menu item exactly, so use the localised name if your system isn't in English.
3. Set your own hotkey. Voila!

I have Safari, Chrome and Firefox installed. Multiple engines are useful for testing websites. It doesn't mean that you need all three open throughout the day.

In Mail, enable junk filtering and sort messages so that the latest ones are at the top. I hardly use Notes these days. If you do, disable the local account so that your notes don't end up living on only one machine.

## Security and backups

A developer machine usually has access to a lot more than the developer's own files. Treat it accordingly.

- Keep security updates enabled in General → Software Update.
- Check **Privacy & Security → FileVault**. Store your recovery key somewhere safe, not in a dotfiles repository.
- Require a password shortly after the screen saver starts or the display turns off. I recommend a 5-second delay; there's a command for it below. Touch ID and Apple Watch unlock make this less annoying where supported.
- Review **Network → Firewall**. Enable it if your workflow allows, and disable sharing services you don't need.
- Use a password manager. I have [1Password](https://1password.com/) and its CLI installed. Don't paste tokens into shell history or put them in version control.
- Review Accessibility, Full Disk Access, Screen Recording and input-monitoring permissions. Grant only what's necessary.
- Set up [Time Machine](https://support.apple.com/en-us/104984) or another real backup strategy. iCloud Drive sync alone is not a versioned backup.
- Keep SIP and Gatekeeper enabled. Investigate software installation warnings rather than turning off macOS protections.

To set the password delay from the terminal and check the result:

```sh
sysadminctl -screenLock 5 -password -
sysadminctl -screenLock status
```

The first command asks for your account password. If you use iPhone Mirroring with automatic authentication, replace `5` with `immediate`: it needs the password to be required immediately.

Siri AI and other AI tools deserve the same consideration. Review which apps and personal information they can access, especially if your machine contains client or employer data. Golden Gate provides a control for excluding apps from Siri, search and suggestions.

## Everyday apps

Here are some apps installed on my Mac that are worth mentioning outside of development:

- [Alcove](https://tryalcove.com) – puts useful information around the MacBook notch.
- [BatFi](https://micropixels.software/batfi/) – flexible, automatic control over charging. In my experience it takes better care of the battery than the built-in tools. [AlDente](https://apphousekitchen.com/) is a good alternative.
- [KeepingYouAwake](https://keepingyouawake.app/) – keep the machine awake during a long-running task.
- [Shottr](https://shottr.cc/) – screenshots with a built-in editor, so I can annotate them on the go.
- [Handy](https://handy.computer) – speech-to-text. Unlike the built-in dictation, it lets you choose between several models.
- [DaisyDisk](https://daisydiskapp.com) and [Pearcleaner](https://github.com/alienator88/Pearcleaner) – inspect storage usage and clean up unused apps. Check what you're deleting.
- [Craft](https://www.craft.do/), [Typora](https://typora.io/) and [NetNewsWire](https://netnewswire.com/) – notes, Markdown and RSS.
- [IINA](https://iina.io/), [ImageOptim](https://imageoptim.com/mac) and [The Unarchiver](https://theunarchiver.com) – small utilities for everyday tasks.

Pick the ones that solve a problem you actually have. Most of the system is usable without additional software.

## What's next?

Now that the Mac is comfortable to work with, let's make it useful for development. The next part covers the terminal, Fish, Homebrew, mise, Git, editors, containers and the rather new problem of managing AI coding agents.

Continue to [Part 2: development tools and AI-assisted workflows](/posts/2026-12-29-macos-golden-gate-for-hackers-2).
