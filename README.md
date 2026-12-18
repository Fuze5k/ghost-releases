# Ghost

[![Download Ghost for Mac](https://img.shields.io/badge/Download_Ghost_for_Mac-macOS_14%2B-111111?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Fuze5k/ghost-releases/releases/latest/download/Ghost.dmg)
![Windows — coming soon](https://img.shields.io/badge/Windows-coming_soon-lightgrey?style=for-the-badge&logo=windows&logoColor=white)

English · [Українська](README.uk.md)

Ghost is an invisible prompter for calls, interviews and talks on macOS. It listens to the call
(or the room), notices questions addressed to you and shows a short answer on a small floating
panel. Screen sharing and screen recording do not capture the panel: the people on the call
see your screen without it. Ghost has no Dock icon and no Cmd-Tab entry, only a menu bar icon.

Answers come from your own accounts: your Claude subscription through the Claude Code CLI,
your ChatGPT subscription through the Codex CLI, or, for faster answers, an Anthropic API key.
Ghost has no server of its own.

## Requirements

- A Mac with macOS 14 Sonoma or newer, Apple Silicon or Intel (one universal app). Intel is built
  but has not been tried on an Intel Mac yet.
- macOS 15 or newer to record your microphone together with the call's audio; on macOS 14 a call
  recording has only the call's audio.
- macOS 26 or newer for on-device translation (translating heard lines, and searching English
  notes for a question asked in another language). On older systems Ghost works without it.
- At least one engine, signed in:
  - Claude Code CLI: `curl -fsSL https://claude.ai/install.sh | bash`, then `claude auth login`;
  - or Codex CLI (ChatGPT): `npm install -g @openai/codex`, then `codex login`.
- Optional: an Anthropic API key (console.anthropic.com → API Keys) for «Швидко» answers. Each
  such answer is billed to your API account. Splitting your documents into facts still uses
  the CLI subscription.

The app's interface is in Ukrainian. It answers in English when asked in English, otherwise
in Ukrainian.

## Install

1. Download [Ghost.dmg](https://github.com/Fuze5k/ghost-releases/releases/latest/download/Ghost.dmg),
   open it and drag Ghost to Applications.
2. Open Ghost from Applications. Ghost is not signed with an Apple Developer ID yet, so the first
   time macOS refuses to open it ("Apple could not verify…"). Then:
   - macOS 15 and newer: System Settings → Privacy & Security → scroll down → «Open Anyway» next to
     Ghost → confirm.
   - macOS 14: right-click Ghost in Applications → Open → Open.
   - Or in Terminal: `xattr -dr com.apple.quarantine /Applications/Ghost.app`, then open it.
3. Keep one copy of Ghost, in Applications: two copies confuse the macOS permissions.

## First run

At the first launch the Ghost window opens on «Підключення» (setup). It shows three steps:
connect one of three (your Claude Code or ChatGPT (Codex) subscription, or your own Anthropic API
key pasted into the field; «Зберегти й перевірити» tells you in one line whether it works, and you
get a key at console.anthropic.com/settings/keys), allow what macOS asks, press «Почати».
Ghost checks by itself what is installed and signed in, and which permissions are given; rows
turn green on their own and a permission that is on folds away. Each row has one button: «Дозволити» (allow) or «Скопіювати» (copy a
Terminal command). The permissions:

1. **Microphone** — to hear the room, and your voice in a call recording.
2. **Speech recognition** — to turn speech into text.
3. **Dictation** (System Settings → Keyboard → Dictation) — not a permission but a switch:
   while it is off, macOS recognizes speech for no app.
4. **Screen & System Audio Recording** — to hear the call's audio and for ⌥S/⌥R screenshots.
   macOS applies it only after Ghost restarts: press «Перезапустити».
5. **Accessibility** — to read the captions of Zoom, Meet, Teams and Slack, with speaker names.

Optional, not in the setup list:

- **Calendar** — asked once, only if you turn on «Бриф перед дзвінком» (a short brief before a call).
- **Translation languages** (macOS 26) — System Settings → General → Language & Region →
  Translation Languages: download the languages you hear. Ghost says which ones are missing.

On the left of the window: «Підключення» (setup), your projects under «Проєкти», and
«Налаштування» (rarely needed switches are under its «Додатково»). Then press «Почати»: the window closes, the question-and-answer mode turns on and the panel stays.

## Main keys

| Keys | What it does |
|---|---|
| ⌥L | Question-and-answer mode on/off: Ghost finds questions to you and answers them |
| ⌥Space | Show the panel with the cursor in «Запитати…» (ask) |
| ⌥↩ | Answer what was said in the last 60 seconds |
| ⌥S | A tip from a screenshot under the mouse |
| ⌥R | Solve the task on the screen: approach, code, complexity |
| ⌥, / ⌥. | The last answer shorter / more detailed |
| Esc | Hide the panel |

The panel never takes the keyboard from the app in front, so slides keep turning.

## Projects («Проєкти»)

A project (a mode) is how Ghost answers plus the materials it answers from. Several come ready, and
after the first launch «Співбесіда» (a job interview, you are the candidate) is the current one, so
Ghost answers an interview with no setup; the others are for a talk, a defence, code, a client call,
a one-on-one and a science conference. Write how to answer in plain words and
drop documents (`.txt`, `.md`, `.rtf`, `.docx`, `.pdf`) onto its «Файли й нотатки» page or the panel. Ghost splits
them into facts once (through the engine) and searches them for each question on the Mac.
«Готові питання» prepares likely questions with draft answers and lets you practice them.

The projects are listed in the window's sidebar: one click opens a project, the green mark shows the
active one, the project Ghost answers in. «Зробити активним» switches to the one you opened.

## Notes folder

On a project's «Файли й нотатки» page, under «Нотатки — в усіх проєктах», you can connect a folder of Markdown notes (for example an
Obsidian vault). Ghost reads it on the Mac, never writes into it, and adds the best-matching
passages to each question, in every project. With Orchestra on the Mac they are also searched by meaning.

## Call recording

Calls are recorded automatically while Ghost is on. Ghost notices a call in any app (Zoom, Meet, Teams, Slack, FaceTime,
Telegram and others) and records the call's audio and your microphone to
`~/Library/Application Support/Ghost/Recordings` (~30 MB an hour). After the call the engine writes
a summary, and a note with the transcript goes to the transcripts folder: `~/Documents/Ghost/Meetings`
by default (Ghost makes it at the first note; macOS may ask once to allow access to Documents),
or another folder chosen in «Налаштування» → «Додатково» → «Записи дзвінків».
The panel's «● Запис» menu ends the recording now and keeps the note, or, with «Видалити запис цього дзвінка…», moves the audio and transcript to the Trash.
Ghost deletes nothing by itself; past 20 GB it asks what to do.

When the call ends, Ghost clears the panel and answer context. During a call, «Нова розмова» clears them manually and keeps recording.

## Privacy

- Public fact lookup sends locally selected public terms to DuckDuckGo, country and series
  codes to the World Bank, and publication DOIs to Crossref and OpenAlex. The DOI cache
  starts when the project is loaded. «Автопошук на цю розмову» opts into paid Haiku web
  searches for this conversation only.
- Nothing goes to a Ghost server: there is none.
- Questions, the matching pieces of your materials and notes, and screenshots go only to the engine
  you chose: Anthropic (Claude CLI or API) or OpenAI (Codex). Documents go to it once, to be split into facts.
- Recordings, transcripts, facts and settings stay on your Mac. The transcript of a call goes only
  to the engine, for its summary. The API key is kept only in the macOS Keychain.
- English speech is recognized on the Mac; Ukrainian and other languages by Apple's speech servers.
  With an Anthropic API key saved, Ghost sends completed lines and answers to Haiku for translation.
  Without a key, translation runs on the Mac.
- The calendar is read only after you turn on «Бриф перед дзвінком».
- With «Швидко» each answer goes to `api.anthropic.com` with your key: the question, the matching
  passages, the project's materials and a screenshot if you took one. «Економно» uses your subscription's CLI.
- The log holds only sizes and times, never text or images.

## Where Ghost cannot hide

- A projector in mirror mode shows the panel: use an extended desktop.
- Sharing the whole screen shows the menu bar icon: hide it in «Налаштування» → «Додатково» → «Вигляд і запуск».
- A camera filming the screen, and people behind you, see everything.
- Before an important call, check it yourself: share your screen and look from another device.

## Google Chrome and Meet captions

Chrome stops updating Meet's captions when the Meet window is on another Space (desktop) or under
another Chrome window, and Ghost then hears nothing new. Ghost notices it and offers
«Перезапустити Google Chrome для субтитрів»: Chrome quits and opens again with a switch that keeps it
drawing; your tabs come back, and you rejoin the call. The switch lasts until Chrome quits.

## Troubleshooting

- **"Ghost can't be opened" / "Apple could not verify"** — see Install, step 2.
- **The «Підключення» section shows red** — follow the row's button; a CLI row gives the command to run.
- **No speech is heard** — turn on Dictation (System Settings → Keyboard → Dictation).
- **Captions are not read** — give Accessibility; turn captions on in the call; in Chrome see above.
- **The call's audio is not heard after allowing Screen Recording** — restart Ghost («Перезапустити»).
- **macOS asks for permissions again after an update** — Ghost is signed ad hoc; allow them again.
- **Two Ghost copies** — delete all but `/Applications/Ghost.app`.

## Report a problem

Open an issue: [github.com/Fuze5k/ghost-releases/issues](https://github.com/Fuze5k/ghost-releases/issues).
Say your macOS version, what you pressed and what you expected. Do not paste call text, keys or screenshots of your screen.

## License

All rights reserved. Free to use; the source is not published. See [LICENSE](LICENSE).
