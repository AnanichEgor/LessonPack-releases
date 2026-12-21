# Lesson Pack

Lesson Pack is a macOS app for English teachers: from a recording of a lesson, or a
document with its text (TXT, MD, DOC, DOCX, PDF), it makes
vocabulary, listening tasks, an article with tasks, a translation task, answer keys,
Word documents and printable pages.

**Platform:** macOS 26 or later on Apple Silicon.

**[⬇ Download LessonPack.dmg](https://github.com/AnanichEgor/LessonPack-releases/releases/latest/download/LessonPack.dmg)**
· [checksum](https://github.com/AnanichEgor/LessonPack-releases/releases/latest/download/LessonPack.dmg.sha256)
· [all releases](https://github.com/AnanichEgor/LessonPack-releases/releases)

## Installation

1. Download `LessonPack.dmg`, open it and drag **Lesson Pack** to **Applications**.
2. Open Lesson Pack and choose where to keep lessons (Documents by default).
3. In **Settings ▸ Language model** enter an OpenAI-compatible server (OpenAI, DeepSeek,
   OpenRouter, or a local LM Studio, Ollama, oMLX), the API key if needed and the model.

Lesson Pack is signed with a Developer ID and notarized by Apple, so macOS opens it without
warnings.

## Updates

Lesson Pack checks this page for a new version at launch and once a day; this can be turned
off in Settings ▸ Updates. Since 1.0.2 it installs the update itself: press **Install Update**,
and Lesson Pack downloads it, checks the developer's signature and opens again. From 1.0.0,
download the new `LessonPack.dmg` and replace the app in Applications. Lessons and settings
are kept.

## Privacy

Speech is transcribed on the Mac. The app connects only to the language model server you set,
to GitHub for updates and to Hugging Face to download the speech model once
(about 490 MB, at the first launch). Nothing about you or your lessons is sent anywhere else.

This repository holds releases only; the source code is private.
