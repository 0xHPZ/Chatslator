# Changelog

All notable changes to Chatslator will be documented in this file.

---

## [1.10.0] - 2027-01-02

### Added
- Support for [HyperChat](https://livetl.app/hyperchat) on YouTube, including regular chat messages, Super Chats, membership milestones, and clicked donation popups with their replies.
- Automatic switching when toggling HyperChat on or off with the **HC** button.

---

## [1.9.2] - 2026-12-27

### Fixed
- Fixed YouTube chat translations disappearing when messages update.

---

## [1.9.1] - 2026-12-16

### Added
- Simplified Chinese (简体中文) interface translation. Thanks to baixiongnull for contributing it!

---

## [1.9.0] - 2026-12-04

### Added
- Translate your draft on YouTube, Twitch, Kick, or Holodex with the Translate button by the emoji picker or with Alt+Enter. The translation replaces the draft so you can review it before sending.
- Under Settings → Preferences → Translate before sending, you can hide the Translate button or record and save a different shortcut. The shortcut works with the button hidden.
- The button and shortcut share 15 free draft translations each day. The quota resets at local midnight. Connect an eligible Patreon membership under Account in the Settings sidebar for unlimited draft translations.
- The Account dialog shows your Patreon membership status, tier eligibility, and the time remaining before you can check your status again.
- Chatslator translates incoming messages and drafts in YouTube live chats embedded on Holodex. Holodex can use its own language, appearance, and filter settings or share them with other platforms.

### Changed
- Settings groups controls under Translation, Appearance, Filters, and Preferences, with a layout that adapts to narrow windows.
- Use the platform picker to edit one platform or select All platforms to apply the current platform's settings across sites.
- The scrollable sidebar menu lets you change the interface language. Send feedback can open your email app or copy the feedback address.
- The Changelog page loads the full release history from GitHub. The What's New dialog shows the highlights selected for each release.

### Fixed
- Live chat translation reconnects automatically on YouTube, Twitch, and Kick when chat loads late or the site replaces it.
- Chatslator discards pending translations when the chat or translation settings change.
- Draft translation on Kick follows the active chat box when you switch channels.
- Reset follows the platform picker's scope and restores defaults for the selected platform or for all platforms.

---

## [1.8.4] - 2026-10-17

### Added
- Arabic interface translation (thanks to Nasy!).
- Right-to-left layout support for Arabic in the popup and settings.

### Fixed
- Improved the display of mixed Arabic/English chat translations, including parentheses and spacing.
- Fixed an untranslated label in the Polish interface (Thanks to Nmrawe).

---

## [1.8.3] - 2026-10-14

### Changed
- Excluded Languages now requires Detect Language because Google doesn't report a message's language when a specific source language is selected.

### Fixed
- Fixed translations showing only the first letter when using a specific source language.

---

## [1.8.2] - 2026-10-05

### Fixed
- Replace display mode now uses the selected translation color on YouTube, Twitch, and Kick.

---

## [1.8.1] - 2026-09-25

### Added
- Polish (pl) translation support (thanks to @Nmrawe on GitHub!).

---

## [1.8.0] - 2026-09-22

### Added
- New Word Exclusion settings for simple words and phrases or advanced regex patterns. Messages that match an exclusion are now skipped before a translation request is sent.

---

## [1.7.2] - 2026-09-17

### Fixed
- Translation issues

---

## [1.7.1] - 2026-09-12

### Fixed
- Twitch popout chat translation issue

---

## [1.7.0] - 2026-09-07

### Added
- Added an Excluded Languages setting. Messages detected in a selected language now stay in their original form instead of displaying a translation.

---

## [1.6.2] - 2026-09-03

### Added
- New "Troubleshooting" page in Settings

---

## [1.6.1] - 2026-08-27

### Added
- New "More extensions" page in Settings, with my other extensions

---

## [1.6.0] - 2026-08-01

### Added
- Chatslator now speaks your language: pick its own display language in Settings, in English, Japanese, Filipino or Malay, with a guide there for anyone who would like to help translate it into theirs
- Each site can now have its own colour, position, languages and on/off state. "Sync across sites" is on by default and keeps all three the same
- You can now turn Chatslator off for just one site
- New option to show where a message came from when you hover a translation
- From and To languages can now be set in Settings, not just in the popup
- Six ready-made translation colours, and a button to restore the original settings
- Languages now show their own name too, like "Japanese / 日本語", and you can search by either name or by code

### Changed
- Redesigned popup, with an animated header that reacts to your mouse and takes on the colour of the site you're watching
- Redesigned settings page: everything in one place, with a preview of how your translations will look
- Settings now save as soon as you change them, so the "Save settings" button is gone
- Your existing settings carry over, and are applied to all three sites

### Fixed
- Kick translations no longer go missing when 7TV is installed
- Messages already in the language you're translating to are now left alone
- The same message appearing twice at once no longer picks up two translations
- A translation that gets stuck no longer holds up the message it belongs to
- Twitch chat no longer jumps to the bottom while you have it paused when using FrankerFaceZ
- Translations show up reliably in YouTube live chat, including the pop-out window
- Vietnamese was misspelled as "Vietlabelse" in the language list

### Improved
- Rebuilt on shared foundations across YouTube, Twitch and Kick, so all three behave the same way
- Translations recover better when the translation service is having trouble
- Under-the-hood improvements for a faster, smoother, and more reliable experience

---

## [1.5.1] - 2026-07-22

### Fixed
- Fixed an issue that caused Twitch reply usernames to be translated when using the FrankerFaceZ (FFZ) Reply Style.

---

## [1.5.0] - 2026-07-20

### Added
- Added a notification panel that appears when you open the extension to keep you informed of important Chatslator updates or known issues. You can dismiss it with a single click, and once dismissed, it won't be shown again.

---

## [1.4.1] - 2026-07-17

### Fixed
- Fixed an issue caused by recent Google changes that could prevent the extension from working correctly

---

## [1.4.0] - 2026-07-17

### Added
- Messages that are already in your target language are now remembered, so repeated appearances won't trigger extra request
- Duplicate message handling: when multiple identical chat messages arrive at the same time, only one translation request is made

### Fixed
- Fixed an issue caused by recent Google changes that could prevent the extension from working correctly

### Improved
- Under-the-hood improvements for a faster, smoother, and more reliable experience

---

## [1.3.6] - 2026-06-23

### Added
- Translate existing chats on YouTube: when you open a live chat, chats already on screen are now translated too

### Improved
- More reliable startup and cleanup during YouTube navigation, reducing stale state and duplicate observers
- Under-the-hood improvements for a faster, smoother, and more reliable experience

---

## [1.3.5] - 2026-06-16

### Added
- Added a Supporters page

### Improved
- Redesigned the options page layout with a new sidebar navigation and refreshed overall UI
- Under-the-hood improvements for a faster, smoother, and more reliable experience

---

## [1.3.4] - 2026-06-10

### Added
- Support for both stable and recommended versions of 7TV.

---

## [1.3.3] - 2026-06-06

### Added
- Support for YouTube Live Chat popout pages (`youtube.com/live_chat?is_popout=1`)

---

## [1.3.2] - 2026-05-27

### Added
- Added a built-in changelog section to the options/settings page

### Fixed
- Fixed an issue where Twitch chat translation would not start properly when navigating to a streamer directly from the Twitch homepage

### Improved
- Improved the extension options/settings page UI and overall experience
- Under-the-hood improvements for a faster, smoother, and more reliable experience

### Misc
- Added more bugs (premium edition 🐛)

---

## [1.3.1] - 2026-05-02

### Added
- Support for Twitch Dashboard pages
- Support for Twitch Moderator pages

---

## [1.3.0] - 2026-04-28

### Fixed
- Resolved a compatibility issue with 7TV that prevented live chat translations from working properly
- Chat translation now works correctly on YouTube, Twitch, and Kick even when 7TV is installed

### Improved
- Improved stability of live chat translation across supported platforms
- Better handling of third-party extension conflicts

### Misc
- Added more bugs (premium edition 🐛)

---

## [1.2.3] - 2026-02-17

### Fixed
- Twitch and Kick chat translations no longer run when the extension is disabled

### Notes
- One bug removed successfully. Two more may have spawned to preserve ecosystem balance.

---

## [1.2.2] - 2026-02-04

### Fixed
- YouTube chat translations no longer run when the extension is disabled

### Notes
- Bug population remains stable despite containment efforts.

---

## [1.2.1] - 2026-02-03

### Improved
- Under-the-hood improvements for a faster, smoother, and more reliable experience

---

## [1.2.0] - 2026-01-27

### Improved
- Under-the-hood improvements for a faster, smoother, and more reliable experience

---

## [1.1.2] - 2025-12-06

### Fixed
- Resolved an issue where Chatslator was not loading or functioning correctly on Kick.com

---

## [1.1.1] - 2025-08-18

### Fixed
- Resolved an issue where “Replace original with translation” did not work as expected

---

## [1.1.0] - 2025-08-14

### Added
- Support for Twitch VOD chat
- Support for Twitch Clip chat

### Improved
- Minor performance improvements and optimizations

---

## [1.0.4] - 2025-07-31

### Fixed
- Fixed message cutoff and scrolling issues on Twitch and Kick

---

## [1.0.3] - 2025-03-21

### Fixed
- Various bug fixes and stability improvements

---

## [1.0.2] - 2025-03-20

### Added
- Support for translating YouTube Super Chats
- Support for translating YouTube Membership messages

---

## [1.0.0] - 2025-03-19

### Added
- Initial release
