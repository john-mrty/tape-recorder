# Tape recorder

Tape (Transcribe and preserve everything) is a macOS menu bar app that records meetings and turns them into Markdown or plain-text files on your Mac. It's built to feel like using a physical device - mechanical buttons and a reel that turns as you record. The display shows elapsed time or counts down to the end of a timed recording. Flip the device around and open the case to adjust the settings.

[![Animated demo of the Tape recorder menu bar app](docs/media/tape-demo.gif)](https://raw.githubusercontent.com/john-mrty/tape-recorder/main/docs/media/tape-demo.mp4)

[Watch the 29-second demo](https://raw.githubusercontent.com/john-mrty/tape-recorder/main/docs/media/tape-demo.mp4)

## How it works

- **Record from the menu bar.** Start an open-ended or timed recording, pause and resume, then stop to transcribe. With calendar permission, Tape uses EventKit to show upcoming meetings and offer to record them.
- **Capture audio locally.** A background process managed by macOS `launchd` uses FFmpeg to capture audio. With BlackHole and a multi-output device configured, it records your microphone and the call audio on separate channels. It falls back to the microphone on its own.
- **Transcribe on the Mac.** The app uses OpenAI’s **Whisper Medium** model (`ggml-medium.bin`) through [whisper.cpp](https://github.com/ggml-org/whisper.cpp). For two-channel recordings, it transcribes each channel separately, then merges the timestamped lines into one transcript with labels for your mic and the call.
- **Save files in a folder you choose.** Transcripts are saved as Markdown or plain text, and you can open recent transcripts from Tape. Automatic naming is optional. When enabled for a manual recording, it sends the first 6,000 bytes of the transcript to Claude Haiku to generate a filename. Turn off automatic naming to keep this workflow local.

## How it’s built

The menu bar app is written in **Swift**, with **SwiftUI** for the recorder interface and **AppKit** for the menu bar and popover. A shell script connects the app to the audio and transcription process, and a small Python script merges the timestamped transcripts from the two audio channels.

The local build compiles the menu bar app with `swiftc`. This repository is a project overview and demo. The app source, recorder backend and installer are currently local.
