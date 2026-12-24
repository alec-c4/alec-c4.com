---
title: 'macOS setup for hackers and power users (macOS Sequoia edition) #1'
description: "How to configure your MacBook if you're a developer or an advanced user"
pubDate: 2024-09-22
slug: 2024-09-22-macos-sequoia-for-hackers
tags: ['Apple', 'macOS']
series:
  id: 'macos-sequoia-for-hackers'
  order: 1
---

On September 16th, Apple released macOS Sequoia 15.0, so I decided to write several articles on how to take it from zero to a development-ready state. I work with Ruby on Rails, JavaScript tooling, Flutter, React Native and some other tools, so my config contains the tools I need for my work. If you use a different toolbox, just swap in your own tools.

## System settings

We will start with Control Center. Firstly, let's enable the battery status widget and set "display percentage" to on. I do recommend removing all items from the menu bar, except

- Focus (Show when active)
- Screen mirroring (Show when active)
- Battery (Always visible)

It is useful, especially if you use a MacBook with a notch.

![Control center](./system-01.png)

Next, let's change the Desktop & Dock preferences. We've made the dock as small as possible and enabled magnification on hover and auto-hide. Also, windows will minimize into the application icon instead of creating extra icons in the dock. To keep the desktop looking clean, we've unchecked the "Show items on Desktop" and "Show items in Stage Manager" checkboxes.

![Desktop and dock](./system-02.png)

To group application windows in mission control, you can check the following switch.

![Desktop and dock](./system-03.png)

Another useful option is preferring to open new tabs instead of new windows.

![Desktop and dock](./system-04.png)

You may need to change the resolution, especially if you use a device with a large screen.

![Display settings](./system-05.png)

I recommend disabling the annoying startup sound and notification sounds. You may want to disable most of the notification banners too, but it's up to you. Personally, I prefer to keep only important notifications.

![Notifications](./system-06.png)
![Sounds](./system-07.png)

Let's update some security preferences. I recommend requiring a password after the screen saver starts, but using a 5 sec delay instead of immediately. But, if you do use the iPhone mirroring app with automatic authentication - you'll have to require the password immediately. Also, you may need to set a lock screen message, e.g. your favorite saying :)

![Lock screen](./system-08.png)

If you own an Apple Watch, you can set it up to unlock your MacBook/iMac.

![Touch ID and password](./system-09.png)

If you have an iCloud subscription, don't forget to enable Desktop & Documents Folders sync.

![iCloud](./system-10.png)
![iCloud](./system-11.png)
![iCloud](./system-12.png)

Next step - trackpad configuration. I recommend setting up tap-to-click, App Exposé ...

![Trackpad](./system-13.png)
![Trackpad](./system-14.png)

... and three-finger window dragging.

![Trackpad](./system-15.png)
![Trackpad](./system-16.png)

## Desktop

To keep the desktop (almost) clean - I recommend using stacks (right-click on the desktop).

![Stacks](./desktop-01.png)

## Dock

Let's clean up our dock and remove icons of unused apps: just drag an icon away from the dock and release it somewhere on the desktop. It is my personal preference, but I like to see the Downloads folder in the dock displayed as a stack and content displayed as a grid.

![Dock](./dock-01.png)

## Launchpad

You may need to sort applications on the Launchpad screen, grouping them into folders.

## Finder

Let's do some tweaks for Finder. You may need to show some places in the sidebar (e.g. home folder) ...

![Finder](./finder-01.png)

... show filename extensions, automatically empty trash, start search in current folder ...

![Finder](./finder-02.png)

... and show full path and status bar at the bottom.

![Finder](./finder-03.png)

Also, you may need to customize your toolbar and add additional buttons, but it is up to you :)

## Safari

Some tweaks for Safari. I recommend disabling the option to "open safe files", ...

![Safari](./safari-01.png)

... show the full URL, set the minimum font size, and, because we are developers (aren't we?), enable the developer tools.

![Safari](./safari-02.png)

One more useful tweak for Safari. To prevent quitting the browser by accident, you can assign another hotkey in System Settings. Go to System Settings → Keyboard → Keyboard Shortcuts → App Shortcuts, click "+", choose Safari, enter `Quit Safari` as the menu title and set your own hotkey. Voila!

![Safari](./safari-03.png)

## Mail

Next stop - Mail.app. Let's enable the option to resend email in case the SMTP server isn't available.

![Mail](./mail-01.png)

Then enable junk mail filtering and ...

![Mail](./mail-02.png)

... change the sorting order to display the latest mail at the top of the list.

![Mail](./mail-03.png)

## Notes

To prevent saving notes which aren't synced with iCloud, I do recommend disabling local notes.

![Notes](./notes-01.png)

We're done with basic system settings, so we can proceed to [part 2](/posts/2024-12-14-macos-sequoia-for-hackers-2) to set up our tooling.
