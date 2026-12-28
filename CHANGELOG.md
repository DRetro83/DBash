# Changelog

The release workflow uses the section of a version as its release notes, and DBash shows the first lines when it offers an update. Keep them short.

## 0.4.10

- **No more green flash at start:** the screen stays plain until the loading screen is there, the basic colours are now those of the Glyph Bash theme (they were green until your settings were read), and the window starts dark instead of white.

## 0.4.9

- **More recommended models** under `hf`: Qwen3.8 27B (smartest that fits on the GPU), Devstral Small 2 (programming, HTML) and Qwen4 35B-A3B (strongest for code).
- **Models bigger than your GPU work now:** Glyph Bash reads how many layers a .gguf has and puts only as many on the GPU as fit (2 GB kept free); the rest runs on the CPU. Slower, but it loads instead of failing.

## 0.4.8

- **DBash is now Glyph Bash.** New name on the loading screen (a two-line pixel logo, GLYPH over BASH), in the title bar, the window, the start menu and every message.
- **Nothing moves:** your folders (`~/DBash/Models`, `~/DBash/Backups`…), settings, chats and the update file `dbash-x.y.z.sh` keep their names, so updates and your models keep working.

## 0.4.7

- **Gemma 4 12B is recommended** under `hf` (and in dbash-get-models.sh, also in its Enter set): everyday chat and writing, good in Dutch, fast.
- **UPDATE ALL is a clear button now:** its own line under Models in 💬, with the number of models and the size (e.g. "⤓ UPDATE ALL (3 · 16.3 GB)"). Before, a small ⤓ and the number were squeezed into the header over the sizes.

## 0.4.6

The same as 0.4.5: its release could not be built because the tag pointed at the wrong commit.

## 0.4.5

- **Update all models at once:** **⤓ N** at 💬 → Models, or type `models update`. One question, then they download one after the other; each old file still goes to old/.
- **The Models header has room again:** the 🔍 that covered the numbers is gone. Finding models on Hugging Face is still the ＋ next to your model buttons, or `hf`.

## 0.4.4

- **＋ next to your model buttons** opens the models from Hugging Face (the same as typing `hf`). Without any model you see **⤓ GET A MODEL** there instead.
- **What is new:** `hf new`, and a section under `hf`, show the popular GGUF models of the last 3 months from well-known uploaders.
- **Model updates say what changed**, such as "+14 MB, changed 2 Dec 2026", and **✕ IGNORE** stops a model update from being reported until the file changes again.
- **The update takes over the start-menu entry**, also when it still pointed at an old AppImage. A start-menu entry that points at a file that is gone now starts the .sh you run.

## 0.4.3

- **Model updates are real now.** DBash remembers which Hugging Face repository a model came from and compares your file with the one there. It only reports an update when the file is really different, and it names the model. UPDATE downloads the new file and moves the old one to old/. Before, it compared the wrong dates and showed "1 update found" for no reason.
- Clean-up: the app logic is split into small files (src/js/README.md), the last Dutch section titles are English, and the backend passes clippy.
- **DBash checks for a new version at every start**, not once a day. Say no once, and it does not ask again for that version (type `update` to get it later).
- **A plain hello gets a plain hello.** The AI no longer starts about Debian when you greet it. In the Free role it is a general assistant for any question; commands only come when you want something done on your PC.

## 0.4.2

- **Tab completes file and folder names**, like in Konsole: `cd Dow` + Tab → `cd Downloads/`.
- **Your own aliases** from `~/.bash_aliases` work in DBash. Their risk label follows what they really do, so an alias with sudo still asks first.
- **3 new lessons:** 11 Network, 12 Archives (tar, gzip), 13 SSH and keys.
- **The list of recommended models** now comes from the DBash repository (`data/models.json`), so it can change without a new version.
- Lesson 9: the process checks wait a moment.

## 0.4.1

- **Loading screen:** a big pixel logo and a short list of real checks at start (terminal, AI engine, model, backup, lessons, updates). Things that are missing show [ !! ], such as no model yet. Any key skips it, and ⚙ → LOOK turns it off.

## 0.4.0

- **Fixed, checked lessons.** The 10 lessons are now a lesson pack. DBash shows each step, checks your exercise itself (exit code, output, folder, files) and moves on. Then comes a quiz and a cheat sheet. They work without AI. The AI gets the current step, so it explains that step and never invents other exercises.
- **Updates itself.** Once a day DBash checks GitHub for a new version. It installs it only after you answer y, and only if the sha256 checksum matches (type `update` to check now).
- **Nothing loads from the internet to draw the screen.** The fonts are built in.
- Coach and Explain now also react to commands that print nothing (`cd`, `mkdir`).
- In a lesson, plain changes in the practice folder (`mkdir`, `touch`, `mv`…) do not ask for confirmation. sudo and DANGER still do.
- Clean-up: the code is split into files, the old restore-point timeline is removed, and tests were added (`npm test`, `cargo test`).

## 0.3.9
- The Model list in the settings shows your real models.

## 0.3.8
- `hf` picks the best file of a model across trusted uploaders. Chats icon before the command book.

## 0.3.7
- Find and download models from Hugging Face inside DBash (`hf`, `hf best`), with a progress bar and resume.

## 0.3.6
- AI roles: Free, Explain, Coach and Teacher. What you already know, cheat sheets into the command book.

## 0.3.5
- Progress bar for apt, a package check before installing, only recent output goes to the AI.

## 0.3.4
- Cleaner apt output and a smarter RUN ALL.

## 0.3.3
- Fix: Timeshift 24.x refused `--tags`.

## 0.3.2
- Copy and paste (Ctrl+C / Ctrl+V, right-click menu), and commands over several lines.

## 0.3.1
- AI memory: MEM %, old output trimmed first, older messages summarized.

## 0.3.0
- A real terminal: one bash session in a PTY, `cd` remembered, live output, Ctrl+C. nano, htop, less and ssh inside DBash. File changes shown as a coloured diff, with backup and UNDO.

## 0.2.x
- ⟲ BACKUP box with Timeshift, the AI reads command output, y/n questions in the terminal.

## 0.1.x
- First real app: local AI with llamafile, real commands with risk labels, sudo in the terminal, command book, keyboard control.
