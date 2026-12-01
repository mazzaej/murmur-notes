---
title: Murmur Notes Privacy Policy
---

# Murmur Notes Privacy Policy

_Last updated: 2026-11-28 (applies from version 1.1)._

Murmur Notes ("the app") is a meeting-notes app for macOS and iPhone published by Eric Mazza.

**Short version:** we don't collect your data. The app has no account, no analytics, no advertising and no servers of ours. Your meetings stay on your Mac or iPhone.

## What the app handles

- **Microphone and system audio.** Used only while you are recording, to produce a live transcript. Transcription runs on your device using Apple's on-device speech recognition. If on-device recognition isn't available on your Mac, the app shows a message and does not transcribe; it never falls back to server-based recognition. Audio is not saved to disk and is not sent anywhere. (Apple may download language models to your device; that is a download to you, not an upload from you.)
- **Notes, transcripts and summaries.** Stored as files on your device in the app's private storage. You can delete a meeting, or all data, at any time (Settings ‚Üí Privacy ‚Üí Delete all data).
- **On-device summaries.** On devices that support Apple Intelligence, summaries, titles and other AI text can be written by Apple's on-device language model. This runs entirely on your device: no key is needed and nothing is sent to us, to any AI service, or anywhere else. This is the default when your device supports it.
- **Your AI API key (optional).** If you choose a cloud AI service in Settings ‚Üí AI (Claude, OpenAI, Google Gemini, OpenRouter, or a server address you enter), your key is stored in the system Keychain on your device and sent only to that service, to authenticate your requests.
- **Settings.** Preferences (such as model name and chosen microphone) are stored locally in the app's preferences.

## What is sent to your AI service (only if you choose a cloud AI service)

If you choose "Cloud AI (your own key)" in Settings ‚Üí AI and pick a service, then when you ask for a summary, enhanced notes, a meeting title, an answer to a question, or a pre-meeting brief, the app sends the relevant notes, transcript text and summary excerpts to the service you chose (Anthropic at api.anthropic.com, OpenAI at api.openai.com, Google at generativelanguage.googleapis.com, OpenRouter at openrouter.ai, or the server address you entered), using your own API key, to generate the result. The app asks for your consent before the first time it does this, and you can withdraw consent in Settings ‚Üí Privacy. That service handles the data under its own terms and privacy policy (for example Anthropic: <https://www.anthropic.com/legal/privacy>). If you point the app at a server running on your own device (such as Ollama at localhost), nothing leaves your device. Nothing is sent unless you request one of these actions.

## What we do not do

- We do not collect, store, sell or share your personal data.
- We do not use analytics, crash-reporting or advertising SDKs.
- We do not track you across apps or websites.

## Diagnostics

"Copy diagnostics" in Settings ‚Üí About places a short report (permission states, device names, recent events) on your clipboard so you can send it to support if you choose. It never contains notes or transcripts.

## Vocabulary and language (optional)
Names and terms you add, and a per-meeting summary language, are stored on your device. They are added to the summary request, so if you choose a cloud AI service they are sent to it together with your notes and transcript, and only when you ask for a summary. On-device summaries send nothing.

## Automation and notifications
Shortcuts, `murmur://` links and AppleScript run on your device and send nothing. Optional notifications are local; they name a meeting but never include its text.

## iCloud sync (optional, off by default)
If you turn on iCloud sync (Settings ‚Üí iCloud sync), your meetings (titles, notes, transcripts, summaries, tags and folders) are stored in your own iCloud account, in the app's private CloudKit database, so your devices stay in step. We cannot see them: there is no Murmur server and the data is not shared with us or anyone else. Apple protects iCloud data under its own terms and privacy policy (and end to end if you use Advanced Data Protection). Audio is never recorded to disk or synced. Turn sync off at any time; copies already in iCloud remain until you delete them in iCloud settings.

## Webhook (optional, off by default)
If you turn on the webhook (Settings ‚Üí Webhook) and enter an address, then each time a summary finishes Murmur Notes sends that summary (meeting id, title, date, template and summary text, never the transcript or your notes) to the address you entered, over HTTPS, and nowhere else. If you add a signing secret it is stored in your Keychain and used to sign each request. You choose the destination and are responsible for it. Turn it off to stop.

## Calendar (optional)

If you turn on "Show upcoming meetings", Murmur Notes reads event titles, times and attendee names from your calendar on your device to show what is coming up and prefill a new meeting. It never changes your calendar, and the calendar data is not sent anywhere. If you start notes from an event, the attendee names are saved in that meeting's notes like any other text you write (and, like your other notes, go to your chosen AI service only if you choose one and ask for a summary).

## Feedback

"Send feedback" opens an email draft in your own mail app, prefilled with permission states, device names and recent events (never notes, transcripts or your key). You can read, edit or delete any of it, and nothing is sent unless you press Send. Thumbs ratings on summaries stay on your device.

## Recording other people

Laws about recording conversations vary. You are responsible for getting everyone's permission before you record a meeting. The app reminds you the first time you record.

## Children

The app is not directed at children under 13.

## Changes

If this policy changes, the updated version will be posted at this address with a new date.

## Contact

ericmazza@icloud.com
