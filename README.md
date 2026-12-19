# Ghost for Mac

Ghost is an **AI meeting assistant and teleprompter for macOS**. A floating panel shows live captions, drafts replies from your project notes, and follows your slides as you present.

[![Download Ghost for Mac](assets/download.svg)](https://github.com/TandemFoundry/ghost-releases/releases/latest/download/Ghost.dmg)

macOS 14+ · Apple Silicon and Intel · [Release notes](https://github.com/TandemFoundry/ghost-releases/releases/latest) · [Українська](README.uk.md)

![Ghost showing a Zoom conversation about a museum tour on the left and a suggested answer about the launch date on the right](assets/ghost-meeting-assistant.jpg)

Ghost is free to use with your own AI account. **English is the default interface.** Switch to Ukrainian under **Settings → Language** or **… → Language** on the panel.

## Quick start

> **Recording is automatic while Ghost is on.** Get everyone's permission first. The red square stops the recording. Hiding the panel keeps it running.

1. Open [Ghost.dmg](https://github.com/TandemFoundry/ghost-releases/releases/latest/download/Ghost.dmg), drag Ghost to **Applications**, and launch it there. If macOS blocks the first launch, see [installation help](#installation-help).
2. In **Setup**, connect Claude through Claude Code CLI, ChatGPT through Codex CLI, or an Anthropic API key. Follow the permission prompts and open the panel from the bottom left.
3. Turn on captions in Zoom, Google Meet, Microsoft Teams, or Slack. Click a speaker's words in **Conversation** (**Chat** on small panels) to draft a reply. Click again to regenerate. **Translate** adds a translation under each line.

**⌥L** toggles automatic Q&A. **Ask** lets you type a question. Choose **… → Hide in menu bar** to hide the panel and **⌥Space** to bring it back.

**Collapse the panel** with the arrows in the upper right. Drag the little ghost to move it, double-click to reopen or right-click for controls. A red dot means recording is still on.

## Give each meeting its own context

Add shared files to a project or connect a folder of Markdown notes, such as an Obsidian vault. In **Preparation**, give each demo, interview, or client call its own talking points, questions, and script. Rehearse in **Practice**.

After the call, search the transcript or review the summary and answers in **Call history**.

## Try the teleprompter

![The current slide's speaker notes appear in the center, with the previous and next lines dimmed](assets/ghost-teleprompter.jpg)

Save the [three-slide sample](examples/gallery-walk.md) with GitHub's **Download raw file** button. Drag it into **Preparation** and choose **Start teleprompter**. Press **⌥→** or **⌥←** to move through the script. **⌥T** switches between the prompter and the conversation.

For your own talk, use a `.md` or `.txt` file with headings like `## Slide 1. Opening`. Match the headings to your slide titles so Ghost can follow the deck.

## Installation help

<details>
<summary>First launch, permissions, and missing captions</summary>

Ghost is ad hoc signed and hasn't been notarized by Apple. If macOS blocks the app, use **System Settings → Privacy & Security → Open Anyway** after confirming you downloaded it from this repository.

In **Setup**, allow Accessibility for captions and Screen & System Audio Recording for call audio. Restart Ghost after granting screen access. If the microphone is silent, check the Microphone and Speech Recognition permissions and enable Dictation under Keyboard.

</details>

## Privacy and costs

With an Anthropic API key, **paid automatic web search is on by default**. For the current conversation, open **Answers** and turn off **Automatic web search**.

<details>
<summary>What stays on your Mac, what gets sent, and screen sharing</summary>

- **On your Mac.** Ghost saves audio locally and writes meeting notes to `~/Documents/Ghost/Meetings` by default. Adding your microphone to a call recording requires macOS 15+. Your API key stays in Keychain.
- **AI services.** Ghost has no backend of its own. Your AI provider receives the context needed for replies and summaries, which can include transcripts, selected notes, files, and screenshots you request. Apple may process speech. With an API key, Ghost uses Haiku for translation. On-device translation requires macOS 26+.
- **Web search.** Even with paid search off, public fact checks can send search terms, paper identifiers, or data codes to DuckDuckGo, Crossref, OpenAlex, or the World Bank.
- **Screen sharing.** Ghost requests that macOS exclude the panel from capture. Test your sharing setup first. A mirrored display can show the panel, and the menu bar icon may be visible.

</details>

[Report a problem](https://github.com/TandemFoundry/ghost-releases/issues/new) with your macOS version and steps to reproduce it. Leave out private data and keys.

[All releases](https://github.com/TandemFoundry/ghost-releases/releases) · [License](LICENSE) · This repository distributes the app. The source is private.
