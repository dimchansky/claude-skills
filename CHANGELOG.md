# Changelog

All notable changes to the plugins in this marketplace are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and each plugin is versioned with [Semantic Versioning](https://semver.org/).

## youtube-transcript

### [1.1.0] - 2026-12-09

#### Security

- `prepare` checks the FFmpeg version before yt-dlp converts downloaded audio, and refuses releases without the 2026 decoder fixes (CVE-2026-8461 in MagicYUV, CVE-2026-125267 in APAC, CVE-2026-145314 in MPEG-1/2). Fixed releases: 9.1+, or 9.0.3, 8.1.4, 8.0.4, 7.1.6, 6.1.7. A downloaded file comes from the site, so a crafted one could reach these decoders. Local files go to Spokenly without FFmpeg and are not checked.
- `doctor` reports a vulnerable FFmpeg as a failure with the fix (`brew upgrade ffmpeg`), and a git or custom build, whose version it cannot compare, as a warning.

### [1.0.3] - 2026-10-08

#### Fixed

- Platform documentation. Spokenly is not macOS-only: Windows and Linux versions also offer local Parakeet/Whisper models and file transcription. What is macOS-only is the CLI and local server the plugin drives, which are documented only for Spokenly's macOS direct-download build. The README now has a component-by-OS matrix and lists what a Windows/Linux port would need. `doctor` and `prepare` messages are corrected.
- Spokenly can now be installed with `brew install --cask spokenly`, which installs the direct-download build. The README, `doctor` and the troubleshooting guide say so.

### [1.0.2] - 2026-10-07

#### Fixed

- `finalize` counted `raw_words` as recognizer segments but `edited_words` as normalized words, so a hyphenated term like "MCP-сервер" counted once in one and twice in the other. Edited text could then look longer than the raw text. Both counts now use the same tokenizer.

### [1.0.1] - 2026-10-07

#### Changed

- Documented the measured editing speed. The bundled `transcript-editor` edits a ~1,000-word chunk in ~22 s. A `general-purpose` fallback takes 3–4 minutes (~9× slower, with equal quality) because it inherits the session's thinking and effort settings. SKILL.md and the troubleshooting guide now say to run `/reload-plugins` when the bundled editor is missing right after installation.

### [1.0.0] - 2026-10-07

#### Added

- `prepare`: downloads the best audio with yt-dlp (3 retries; re-fetches incomplete metadata) and transcribes it locally with the Spokenly CLI, keeping word timestamps. It maps YouTube chapters to sentence boundaries, splits the text into balanced chunks for parallel editing, and writes self-contained editing tasks with a glossary built from the title, description, tags and chapters.
- `transcript.raw.md`: a readable raw transcript with chapter headings, available within seconds (fast path for summaries and Q&A).
- `transcript-editor` subagent: Read/Write only, Sonnet, with a prompt-injection guard. It edits in a single pass: a ~1,500-word chunk takes ~5 minutes instead of ~10, and benchmarks against Opus show no loss in quality.
- `finalize`: merges the edited chunks and restores chapter headings with timestamp links. It runs QA checks (length ratio, word similarity, headings, leftover `[Music]` markers) and writes `changes.md` with every word-level edit.
- `doctor`: checks macOS, Python, yt-dlp (including its age), ffmpeg, deno and Spokenly (version, build, server, CLI, selected model), and prints the fix for each problem.
- Local audio/video files as input, with `--context` for names and terms.
