# Promptulator

Turn a rough brief and up to four reference images into a structured prompt you can copy into your AI tool of choice. Promptulator asks for missing details, recommends a model and reasoning level, and explains what to expect from the finished prompt.

![Promptulator desktop interface](cockpit.png)

## Download

[Get the latest version for Windows or macOS](https://github.com/akgrim/Promptulator/releases/latest)

| Computer | Download | Installation |
| --- | --- | --- |
| Windows x64 | File ending in `windows-x64.exe` | Run the setup program and select the installation folder. |
| Mac with Apple silicon | File ending in `macos-arm64.dmg` | Open the disk image and drag Promptulator to Applications. |
| Intel Mac | File ending in `macos-x64.dmg` | Open the disk image and drag Promptulator to Applications. |

The Windows ZIP is an alternative for portable use. Extract the entire folder before opening Promptulator.exe. The Windows installer has no publisher signature. The Mac builds have no Apple notarization. Your operating system may block the app. Check your download against the SHA-256 file included with each release.

## First mission

1. Open **Sign in** or **Config → Models**. Choose ChatGPT with an eligible account, a configured Claude Code installation or a local Ollama model. Optional API connections are under **Advanced**. Provider charges and usage limits may apply.
2. Describe what you need, add any references, and press Enter. Leave the strategy on **Auto** or choose your target model and orchestration manually.
3. Answer any follow-up questions, review the mission brief, then select **Copy Prompt**.

## Privacy

Each request includes the current conversation and its images. Start a new mission before switching providers if you want to keep past material separate. Chat history and compressed images are stored locally without encryption. Use a local Ollama model if you want to keep inference on your device.

This repository hosts downloads and documentation. The application source is not included. Please omit API keys, personal prompts, account details and private images from public issues.
