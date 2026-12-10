# Smart Sound Vault

[English](README.md) · [简体中文](README.zh-CN.md)

Smart Sound Vault is a desktop sound library for indie game developers and sound designers. Describe the sound you need, audition it in your own library, and drag the edited audio straight into your DAW. Try a search like `boots crunching on gravel` when you don’t know the filename.

[Download the latest release](https://github.com/SilenceNoob/smart-sound-vault/releases/latest) · [All releases and changelogs](https://github.com/SilenceNoob/smart-sound-vault/releases)

This is the app’s public release repository. It hosts downloads, release notes, and the files used by the in-app updater. The application source code is not published here.

## What you can do

- **Organize your library.** Index an existing folder, track file changes, and group sounds with tags, batch tagging, and favorites.
- **Find sounds by name or by meaning.** Search with keywords and `#tag` filters, describe a sound to search by meaning, or combine the two. You can also find sounds similar to a clip in your library.
- **Audition and edit.** Select a region in the waveform, inspect its spectrogram, and preview fades, EQ, gain, or a seamless loop before exporting.
- **Take the result into your project.** Export the selected region or the whole sound as a WAV with your edits applied, or drag it straight into your DAW or file manager.
- **Generate a sound from a prompt.** The optional ElevenLabs integration requires your own API key.

The interface is available in English and Simplified Chinese.

## Download and install

Open a release and choose the package for your platform under **Assets**. GitHub’s **Source code** ZIP and TAR.GZ files are snapshots of this release repository. They contain neither the app nor its source code.

| Platform | Package | First-time setup |
| --- | --- | --- |
| Windows (x64) | `smart-sound-vault-v*-x86_64-pc-windows-msvc.zip` | Extract the entire ZIP to a folder. Run `Install.cmd` to install the bundled Visual C++ runtime, then open `smart-sound-vault.exe`. |
| macOS (Apple Silicon) | `smart-sound-vault-v*-arm64.dmg` | Open the DMG and drag **Smart Sound Vault** into **Applications**. |
| Linux (x86_64, when available) | `smart-sound-vault-v*-x86_64-unknown-linux-gnu.tar.gz` | Extract the archive and run `./smart-sound-vault`. Run `./install.sh` if you’d like an app-menu shortcut. |

Package availability varies by release. If the latest release doesn’t have a build for your platform, check [all releases](https://github.com/SilenceNoob/smart-sound-vault/releases) for the most recent compatible package.

## Get started

1. Choose **Library → Set Library Folder** to index your collection, or **File → Open** to audition a single file.
2. Use **Keyword** search to find sounds without downloading a model. For semantic search, open **Tools → Resource Manager**, download the model, and let the app index your sounds for semantic search. Inference runs locally once the model is installed.
3. Try an English phrase in semantic search. If you want to use non-English phrases, configure a DeepSeek API key in **Settings** to translate those queries. Keyword search does not need a key.

## Update or roll back

Open **About → Check for Updates**. If a new build is available for your platform, the app downloads and installs it from GitHub Releases. Click **Restart Now** to start using it. If the previous version was backed up, **About → Restore Previous Version** lets you switch back.

## Support development

Smart Sound Vault is free to download and use. If it saves you time and you’d like to support its development, you’ll find the donation options under **About → Donate**. Donations are entirely optional.
<img width="898" height="598" alt="NewCover" src="https://github.com/user-attachments/assets/be160705-122a-4944-9fad-b444ab974778" />
<img width="416" height="584" alt="ScreenShot01" src="https://github.com/user-attachments/assets/9f6d4527-1dd6-4e0a-bf99-d5a1487e9d26" />
<img width="956" height="298" alt="ScreenShot02" src="https://github.com/user-attachments/assets/2ea12a9f-0bd9-46b9-bbc4-2e716626c58c" />
