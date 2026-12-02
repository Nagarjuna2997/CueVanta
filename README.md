<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="CueVanta icon">
</p>

<h1 align="center">CueVanta</h1>

<p align="center">
  <strong>Your free, private AI copilot for interviews and meetings on Mac</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-000000?logo=apple&amp;logoColor=white" alt="macOS 14 or later">
  <img src="https://img.shields.io/badge/Apple%20Silicon-M1%20or%20later-000000" alt="Apple Silicon">
  <img src="https://img.shields.io/badge/Swift-6-F05138?logo=swift&amp;logoColor=white" alt="Swift 6">
  <img src="https://img.shields.io/badge/no%20account-no%20telemetry-2EA44F" alt="No account, no telemetry">
</p>

<p align="center">
  CueVanta listens to both sides of your call and transcribes it on your Mac.<br>
  When the other side asks a question, it suggests an answer in a floating panel
  that is <a href="#privacy-and-screen-sharing">hidden from screen sharing</a>.
</p>

<p align="center">
  <a href="https://github.com/Nagarjuna2997/CueVanta/releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Mac-0A84FF?style=for-the-badge&amp;logo=apple&amp;logoColor=white" height="44" alt="Download for Mac"></a>
  <a href="#windows-preview"><img src="https://img.shields.io/badge/Windows%20preview-0078D4?style=for-the-badge" height="44" alt="Windows preview"></a>
</p>

<p align="center">
  <img src="docs/images/new-session.png" width="560" alt="Starting an interview session with a resume and a job description attached and STAR answers">
</p>

## Why CueVanta

Paid AI meeting and interview assistants charge a monthly subscription. They also send your audio to their servers.

CueVanta is free and open source, and it runs on your Mac. Speech is turned into text on your Mac, so your audio
never leaves it. You pick the AI that writes the answers:

- **Ollama:** free, and runs offline on your Mac. Nothing leaves your computer.
- **OpenRouter:** a free key with free models. It costs $0, and you don't need any paid key.
- **Groq:** a free key with fast free models, enough for about 55 to 60 answers a day per model.
- **Your own key** for Claude, ChatGPT or Gemini.

Add backups, and when one provider can't answer (say, OpenRouter's 50 free requests a day are used up), the next one
does. End with Ollama, and the answers never stop.

Use it for job interviews, team meetings, sales calls and study sessions. There's no account to create and no
telemetry.

## Download and install

1. Download the `.dmg` file from the [latest release](https://github.com/Nagarjuna2997/CueVanta/releases/latest).
2. Open it and drag **CueVanta** into **Applications**.
3. Open CueVanta from **Applications**.

**The first time you open it,** macOS may say it can't check CueVanta for malicious software. That's because the app
isn't notarized by Apple yet. Close the message (don't move the app to the Trash), then do one of these:

- Go to **System Settings > Privacy & Security**, scroll down, click **Open Anyway** and confirm.
- On macOS 14 Sonoma, you can also right-click CueVanta in Applications and choose **Open**.

**Requirements:** macOS 14 Sonoma or later on a Mac with Apple Silicon (M1 or later). About 150 MB of disk for the
speech model, plus about 2 GB for `llama3.2` if you use Ollama.

### Windows (preview)

CueVanta 1.1.0 for Windows is out as a preview, for Windows 10 (version 2004 or later) and Windows 11 on 64-bit PCs.
Download `CueVanta-win-Setup.exe` from the
[Windows release](https://github.com/Nagarjuna2997/CueVanta/releases/tag/windows-v1.1.0), run it, then open CueVanta
from the Start menu. The installer isn't signed yet, so SmartScreen may say "Windows protected your PC": click
**More info**, then **Run anyway**. To use CueVanta without installing it, unzip `CueVanta-win-Portable.zip` into any
folder and run `CueVanta.exe`.

It works like the Mac app. The shortcuts use <kbd>Ctrl+Shift</kbd> instead of <kbd>⌥⌘</kbd> (for example
<kbd>Ctrl+Shift+L</kbd> starts or stops listening), and API keys are kept in Windows Credential Manager. If CueVanta
can't hear you, turn on **Let desktop apps access your microphone** in Windows Settings > Privacy & security >
Microphone.

## Get started in 5 minutes

1. **Choose your AI.** Click the CueVanta icon in the menu bar, choose **Settings…** and open the **AI** tab. Then
   pick one:

   - **Ollama (free, offline).** This is the default, so there's nothing to change in CueVanta. Install Ollama,
     start it and download a model in Terminal:

     ```bash
     brew install ollama
     ollama serve           # keep this window open (or open the Ollama app instead)
     ollama pull llama3.2   # run this in a second Terminal window
     ```

     No Homebrew? Get Ollama from [ollama.com/download](https://ollama.com/download).
   - **OpenRouter (free key, free models).** Create a free account and a key at
     [openrouter.ai/keys](https://openrouter.ai/keys). In **Settings > AI > Provider**, choose
     **OpenRouter (free models)**. Paste the key into **API key** and click **Save**. **Free models only** is on by
     default, so you pay nothing. Free models allow 50 requests a day (1,000 once you've bought $10 of credits) and
     20 a minute. Each answer is one request, and Settings > AI shows how many are left today.
   - **Groq (free key, fast models).** Create a free key at
     [console.groq.com/keys](https://console.groq.com/keys). In **Settings > AI > Provider**, choose
     **Groq (free plan)**, paste the key into **API key** and click **Save**. Groq's free plan allows about 30 requests
     a minute and 1,000 a day per model, but only 200,000 tokens a day per model, which is about 55 to 60 answers.
     Groq says it doesn't train on what you send.
   - **Claude, ChatGPT or Gemini (your own key).** In the same place, choose **Claude (Anthropic)**,
     **ChatGPT (OpenAI)** or **Gemini (Google)**. Paste your key into **API key** and click **Save**. The key is
     stored in the macOS Keychain. The provider bills you for what you use.

   <p>
     <img src="docs/images/settings-openrouter.png" width="400" alt="Settings, AI tab: the Provider picker and the steps to get a free OpenRouter key">
     <img src="docs/images/settings-ai.png" width="400" alt="Settings, AI tab: the API key field with Save, the model and Free models only">
   </p>

2. **Allow two permissions.** The first time you open CueVanta, a welcome guide asks for them. You can always find
   them in **Setup** in the CueVanta window. Click **Request Access** for each one:

   - **Microphone**, so CueVanta hears you.
   - **Screen & System Audio Recording** (called Screen Recording on macOS 14), so it hears the other people through
     your Mac's audio. macOS keeps system audio under this permission. Turn on CueVanta in System Settings, then
     click **Quit & Reopen** when macOS asks, or **Reopen CueVanta** in Setup. CueVanta only reads your screen when
     you ask it to.

   While you're in Setup, run **Audio Check** to see both input levels, and the **Hiding from Screen Sharing** test.

   <p><img src="docs/images/setup.png" width="720" alt="Setup with the Microphone and Screen &amp; System Audio Recording permissions"></p>

3. **Add your resume and the job description.** Open **Knowledge** and click **Import…** to add PDF, Word (.docx),
   text or Markdown files, or drag them into the window. Click **New Note…** to write your own notes, like talking
   points. CueVanta indexes everything on your Mac, and each answer uses the parts that match the question.
   Everything in Knowledge is used automatically: you don't have to attach it to each session. For STAR answers about
   your own experience, CueVanta always brings in the closest parts of your resume, so the story uses your real
   details instead of blanks like "[company]".

   <p><img src="docs/images/knowledge.png" width="720" alt="Knowledge with a resume and a job description"></p>

4. **Start a session.** On **Home**, click **New Session…** (it's also in the menu bar menu). Then:

   - pick a profile, such as **Job interview**;
   - check the knowledge items (all of them start ticked; untick any this session shouldn't use);
   - choose the **Answer format**: Short, Detailed, STAR or Technical;
   - leave **Answer questions automatically** on, so answers appear without a click;
   - click **Start Session**.

   <p><img src="docs/images/home.png" width="720" alt="Home, with the New Session button"></p>

5. **Take your call.** Join it as usual. The CueVanta window steps aside, and the floating panel becomes the whole
   app: the **transcript on the left**, the **suggested answers on the right**, and the question box at the bottom.

   - **Me** lines are what your microphone hears. **Them** lines come from your Mac's audio.
   - When the other side asks a question, a suggested answer streams in on the right.
   - Switch between **Short**, **Detailed**, **STAR** and **Technical** at any time. Technical writes code only for
     a coding problem; "Tell me about yourself", small talk and other questions get an answer you can just say.
   - **To get an answer right now,** click **Answer Now** at the bottom, or press <kbd>⌥⌘↩</kbd>
     (Option-Command-Return) from any app. CueVanta answers the latest question it heard.
   - **To ask your own question,** type it in the box and press <kbd>Return</kbd> or click **Send**.
   - **Analyze Screen** reads the screen under the pointer, such as a coding problem or a slide, and answers it.
   - **A long page that needs scrolling?** Press <kbd>⌥⌘A</kbd> (Option-Command-A) to add the screen to the
     screenshot tray, scroll, and press it again for the next part, up to 6 screenshots. Then press
     <kbd>⌥⌘G</kbd>, or click **Answer** in the tray, for one answer from all of them. **Clear** empties the tray.
   - Collapse the panel to a compact bar, or turn on click-through (<kbd>⌥⌘K</kbd>) so clicks go to the app
     underneath. Set its opacity in the panel before the call, or in **Settings > Overlay**.
   - Pause and resume listening, or click **Stop** to end the session. Stop also closes the floating panel.

   The session keeps running in the floating panel even if you close the main CueVanta window. Closed the panel?
   Click the CueVanta icon in the menu bar and choose **Show Floating Window**, or press <kbd>⌥⌘O</kbd>
   (Option-Command-O).

   Tip: wear headphones. Otherwise your microphone also hears the other side through your speakers.

6. **After the call.** When you click **Stop**, CueVanta saves the session. Nothing pops up on screen, so a screen
   share never shows the main window. Open CueVanta (click it in the Dock, or **Open CueVanta** in the menu bar) and it
   shows the session you just finished in **History**. There you find the transcript, every answer (pinned ones
   first), insights such as your share of the talking and your filler words, and a summary written by your AI.
   Click **Export Markdown…** or **Copy as Markdown** to keep a copy anywhere.

## Backup providers

Free plans run out. In **Settings > AI > Backup Providers**, click **Add Backup** and pick up to three providers that
answer, in order, when your main one can't: its free requests are used up, it's limiting requests, it's out of credit,
it can't be reached, or it's too slow to start. A provider that needs a key can be picked once you've saved one: choose
it as the **Provider**, save its key, then choose your main provider again. Ollama needs no key and never runs out, so
put it last.

- Each answer says which provider and model wrote it. When a backup answered, the floating window adds one quiet line,
  such as "OpenRouter's free requests are used up, so Gemini answered."
- CueVanta remembers a provider that ran out and skips it until it resets. OpenRouter's free requests reset at 00:00
  UTC.
- It never switches once an answer has started, and never when a model declined to answer or the conversation is too
  long.
- With Ollama among your backups, the running summary of long calls and the summary after each session are written by
  Ollama, so your main provider's free requests or credit go to answers.
- A profile's own model applies to your main provider only. Each backup uses the model chosen for it in Settings > AI.

## Updates

CueVanta checks GitHub once a day for a new version. When one is out, you get a macOS notification, and Home and the
menu bar show a **Download** button. Click it, open the new `.dmg` and drag CueVanta into **Applications** to replace
the old copy; your sessions, knowledge and settings stay as they are. You can also choose **Check for Updates…** in the
CueVanta menu or the menu bar at any time, and turn automatic checks off in **Settings > General**. No notification
appears during a session; it waits until you stop.

Version 1.0.0 didn't have this yet. If you installed 1.0.0, download the latest version once from
[Releases](https://github.com/Nagarjuna2997/CueVanta/releases/latest); after that, CueVanta tells you about updates.

## Features

- **Hears both sides.** Your microphone is "Me" and your Mac's audio is "Them", so it works with any call app.
- **Transcribes on your Mac** with [WhisperKit](https://github.com/argmaxinc/argmax-oss-swift). Pick the Tiny, Base or
  Small model, English-only or multilingual, in Settings > Speech.
- **Suggests answers** when the other side asks a question, as Short, Detailed, STAR or Technical. Pin, copy and
  browse earlier answers.
- **Fast.** About 0.9 seconds from the end of a question to the first word of the answer, measured with Ollama and
  `llama3.2` on a MacBook Pro with Apple M6.
- **Grounded in your documents.** Knowledge search runs on your Mac, and each answer shows which documents it used.
- **Screen analyzer.** Reads the screen under the pointer and answers a coding question, a multiple-choice question
  or a slide. For a long page, add up to 6 screenshots as you scroll and get one answer from all of them. Models that
  read images get the screenshots too.
- **Profiles:** Interview (with role, company and years of experience), Trivia and Custom (your own instructions).
  Each one has its own default format, documents and model.
- **Long calls keep working.** Older parts of the conversation are folded into a running summary.
- **A floating panel** that stays on top, even over full-screen apps, and is hidden from screen sharing. It has
  adjustable opacity, a compact bar and click-through.
- **History** with transcripts, answers, insights, summaries and Markdown export. You can also record both sides'
  audio (off by default).
- **Global hotkeys** for every main action.
- **Any AI:** Ollama, OpenRouter, Groq, Claude, ChatGPT, Gemini, or any OpenAI-compatible server such as LM Studio or
  llama.cpp, with up to three backups that answer when the first can't.
- **No account, no sign-up, no telemetry.**

## Keyboard shortcuts

They work in any app.

| Action | Default shortcut |
|---|---|
| Start / stop listening | <kbd>⌥⌘L</kbd> |
| Answer now | <kbd>⌥⌘↩</kbd> |
| Analyze screen | <kbd>⌥⌘G</kbd> |
| Add screenshot | <kbd>⌥⌘A</kbd> |
| Show / hide overlay | <kbd>⌥⌘O</kbd> |
| Cycle response format | <kbd>⌥⌘T</kbd> |
| Overlay click-through on / off | <kbd>⌥⌘K</kbd> |
| Previous answer | <kbd>⌥⌘[</kbd> |
| Next answer | <kbd>⌥⌘]</kbd> |

⌥ is Option, ⌘ is Command and ↩ is Return. Change or clear any of them in **Settings > Hotkeys**. The ⌘ button in
the panel lists them too.

While the screenshot tray holds screenshots, **Analyze screen** answers from them instead of taking a new one.

## Privacy and screen sharing

### Your data

- **Your audio stays on your Mac.** Speech recognition always runs on your Mac. Audio recording is off by default,
  and recordings stay on your Mac too.
- **Screenshots stay in memory.** CueVanta never saves a screenshot to disk. Screenshots in the tray are read on
  your Mac, and nothing is sent until you ask for the answer. The tray empties after the answer, when you click
  **Clear**, when a session stops, and when CueVanta quits.
- **With Ollama on your Mac, nothing leaves it.** Once the models are downloaded, CueVanta works offline. A cloud
  provider you add as a backup gets the conversation whenever it answers instead.
- **With a cloud AI** (Claude, ChatGPT, Gemini, OpenRouter or Groq) or a server on another computer, that service
  receives:
  - with each answer: the transcript, the matching knowledge snippets and, when you analyze the screen, the screen
    text. Models that read images may also get the screenshots; turn off **Send screenshots to models that can read
    images** in Settings > AI to send only the text;
  - after each session: the transcript, to write the summary. Turn off **Summarize each session when it ends** in
    Settings > Privacy to stop this.
- **Backups** get the same data when they answer instead of your main provider. With Ollama among your backups,
  Ollama also gets the transcript to write summaries, even when your main provider answers. Settings > AI and New
  Session name every company in your chain.
- **OpenRouter** passes each request to the company that runs the model. Some free models may log prompts or train
  on them. Your [OpenRouter privacy settings](https://openrouter.ai/settings/privacy) decide which companies can get
  them. For confidential calls, use Ollama.
- **Free tiers:** on Gemini's free tier, Google may use what you send to improve its products, and human reviewers may
  read it. Groq says it doesn't train on what you send.
- **Keys** are kept in the macOS Keychain. Everything else is in CueVanta's own folder on your Mac. **Settings > Data**
  shows it, and **Delete All Data…** removes it all, keys included.
- **Network:** CueVanta only connects to Hugging Face (to download the speech model), your Ollama server, the AI
  providers or servers you chose (your main provider and any backups), and GitHub once a day to see whether a new
  version is out (only the app's name and version are sent; turn it off in Settings > General).

### Hidden from screen sharing

The panel asks macOS to leave it out of screen captures (`NSWindow.sharingType = .none`). Whether that works depends
on your macOS version and on how the other app captures the screen.

Tested on macOS 27.0 with Apple M6:

| Capture | The panel |
|---|---|
| Screenshots (<kbd>⇧⌘3</kbd>, <kbd>⇧⌘4</kbd>, ScreenCaptureKit) | Hidden |
| Screen recordings (<kbd>⇧⌘5</kbd>, ScreenCaptureKit streams) | Hidden |
| Window pickers (the list of windows an app offers to share) | Its title and position can be listed, but its contents can't be captured |

**Not tested yet:** Zoom, Microsoft Teams, Google Meet, Slack, Discord, Webex, FaceTime, OBS, and older capture
methods (`CGWindowListCreateImage`, `CGDisplayStream`, `AVCaptureScreenInput`). Reports from others say such
windows can show up in some captures on macOS 15.4 and later 15.x releases, and in some capture paths on macOS 26.

**Before you rely on it:** run **Hiding from Screen Sharing** in Setup, try a test call in your meeting app, and
share a single window or tab instead of your whole screen when you can.

## Troubleshooting

**The other side isn't transcribed (no "Them" lines).**
CueVanta hears the other side through your Mac's audio. In **Setup**, **Screen & System Audio Recording** should say
**Allowed**. If it doesn't, click **Request Access**, turn on CueVanta in System Settings, then click
**Reopen CueVanta**. Next, run **Audio Check** while a video plays in another app. If the audio is very quiet, turn
up the volume in your call app.

**"Ollama isn't running."**
Open the Ollama app, or run `ollama serve` in Terminal and leave the window open. If the model is missing, run
`ollama pull llama3.2`. Then click **Check Again** in Settings > AI.

**An answer says another provider wrote it.**
Your main provider couldn't answer, so a backup did. **Settings > AI > Backup Providers** shows which providers are
skipped right now, and until when.

**The floating panel is closed or off-screen.**
Click the CueVanta icon in the menu bar and choose **Show Floating Window**, or press <kbd>⌥⌘O</kbd>. If the panel
was on a display that's gone, it moves back to the top-right corner of your main screen.

**CueVanta isn't in the list in System Settings.**
macOS only lists an app after it asks for access. In CueVanta, open **Setup** and click **Request Access**. That adds
CueVanta to the list and opens the right page in System Settings, where you can turn it on.

**Two copies of CueVanta are running after Quit & Reopen.**
Keep the one in Applications. Quit both from their menu bar icons (**Quit CueVanta**), eject the CueVanta disk image
if it's still open, and open CueVanta from **Applications** again.

**The first session takes a while to start.**
The first time, CueVanta downloads the speech model and prepares it for your Mac. This happens once per model, and
again after a macOS update. Later sessions start quickly.

## Responsible use

You are responsible for following the law and the rules of every conversation you use CueVanta in. Recording and
transcription laws differ by country and state. Some places require everyone's consent before a conversation is
recorded or transcribed, even if nothing is saved. Tell the people you speak with that you're transcribing the call.
Don't use CueVanta where an interview, exam or platform forbids outside help.

## Build from source

You need Xcode 26 or later. The app icon is an Icon Composer file, which older Xcode versions can't compile.

```bash
git clone https://github.com/Nagarjuna2997/CueVanta.git
cd CueVanta
open CueVanta.xcodeproj
```

Press <kbd>⌘R</kbd>. Swift packages (WhisperKit and its dependencies) resolve on the first build.

**Signing.** To keep macOS permissions across rebuilds, sign with your own Apple developer team. Copy
`Config/Local.example.xcconfig` to `Config/Local.xcconfig` and set `DEVELOPMENT_TEAM` to your team ID. That file is
git-ignored, and a free Apple account works. Without it, macOS asks for the permissions again after every rebuild.

**Tests.**

```bash
xcodebuild test -project CueVanta.xcodeproj -scheme CueVanta -destination 'platform=macOS' -only-testing:CueVantaTests
```

Tests that need Ollama skip when it isn't running. Set `TEST_RUNNER_CUEVANTA_MODEL_TESTS=1` to also run the tests
that download a real WhisperKit model. Set `TEST_RUNNER_CUEVANTA_OPENROUTER_LIVE=1` for two checks against
OpenRouter's public model list, which are free and need no account.

**Architecture.** CueVanta is one SwiftUI + AppKit app target, in Swift 6 with strict concurrency.

| Folder | What it does |
|---|---|
| `App/` | App entry, app delegate and `AppModel`, which owns the services |
| `Audio/` | Microphone (AVAudioEngine) and system audio (ScreenCaptureKit) capture |
| `Transcription/` | Voice activity detection, WhisperKit, transcript assembly, echo filter |
| `LLM/` | Question detection, prompts, answer engine, the backup chain, and the Ollama, Anthropic and OpenAI-compatible backends (OpenAI, Gemini, OpenRouter, Groq) |
| `Knowledge/` | Document import, chunking, embeddings, hybrid search |
| `Screen/` | Screen capture, Vision text recognition, screen analyzer, capture-hiding self-test |
| `Overlay/` | The floating panel |
| `Sessions/` | Session control, storage, Markdown export, insights, summaries |
| `Profiles/`, `Hotkeys/`, `Permissions/`, `Settings/`, `MenuBar/` | Profiles, global hotkeys, permission checks, settings storage, menu bar menu |
| `UI/` | Main window, Settings and onboarding |

## License

MIT. See [LICENSE](LICENSE).
