# RustyCut

<p align="center">
  <img src="assets/branding/rustycut-logo.png" width="160" alt="RustyCut logo">
</p>

<h3 align="center">Create without limits. Edit on your own terms.</h3>

<p align="center">
  <strong>A powerful, local-first, cross-platform video editor built with Rust.</strong>
</p>

<p align="center">
  <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Engine-Rust-orange?logo=rust&logoColor=white" alt="Rust"></a>
  <img src="https://img.shields.io/badge/Workflow-Local--First-8170b8" alt="Local first">
  <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-6f60a8" alt="Platforms">
  <img src="https://img.shields.io/badge/Automation-MCP%20%2B%20JSON--RPC-8170b8" alt="Automation">
  <img src="https://img.shields.io/badge/Status-Development-777777" alt="Development status">
</p>

---

## 🎬 Make every frame yours

RustyCut brings a complete creative workflow into one native application. Build edits with a multi-track timeline, shape motion with keyframes, refine sound, apply effects, create captions, and export finished videos—all from your desktop or mobile device.

Designed around a local-first workflow, RustyCut keeps your media on your device and gives creators powerful editing tools without requiring a cloud editing subscription.

## ✨ Features

| Feature | Description |
|---|---|
| **Automatic captions** | Transcribe speech locally, style captions, and place them directly on the timeline. |
| **Voice isolation** | Separate voice from music or background noise, or remove voice while controlling each stem independently. |
| **Text-to-speech & voice cloning** | Generate speech with local voices and create a voice from a short recording on supported desktop workflows. |
| **Background removal** | Cut out people or objects, use chroma key, and combine masks with modes and keyframes. |
| **Keyframe animation** | Animate position, scale, size, rotation, opacity, volume, and effect parameters with a built-in curve editor. |
| **Clip & title animation** | Use In, Out, and Loop animations on clips, images, titles, and shapes, with previews. |
| **Effects & transitions** | Explore 100+ effects, filters, transitions, and 25 sound effects, including cinematic looks, shakes, impacts, retro treatments, and wipes. |
| **Speed controls** | Create speed ramps and custom curves, freeze frames, and reverse footage. |
| **Enhance & stabilize** | Improve soft or older footage up to 2K and stabilize shaky shots. |
| **Precision editing** | Split, trim, ripple, merge, and link captions or overlays; use an optional magnetic timeline. |
| **Multi-track editing** | Layer video, still images, titles, and shapes across multiple tracks and cuts. |
| **Titles & shapes** | Customize fonts, strokes, shadows, plates, colour emoji, gradients, stars, outlines, and multilingual presets. |
| **Audio tools** | Record voiceovers, denoise, enhance voice, normalize loudness, and apply creative voice effects. |
| **High-quality export** | Export with H.264, HEVC, and AV1, up to 4K at 60 FPS and 10-bit colour where supported by the encoder. |
| **Proxy workflow** | Use built-in proxies for smoother editing with high-resolution footage. |
| **Resilient preview** | Preview rendering is designed to continue through certain graphics-device failures. |
| **Automation & scripting** | Connect compatible AI agents through MCP, use the JSON-RPC API, or use command-line tools in source builds. |

## 🔒 Local-first by design

- Your source media stays on your device during normal editing.
- AI models are downloaded when needed and can work offline after they are installed.
- No account is required for the core editing workflow.
- Exports do not add an editor watermark.
- Network access is used for actions such as downloading models, updates, or other resources—not for uploading your footage as part of ordinary editing.

## 🖥️ Platforms

RustyCut is designed for:

- **Windows**
- **macOS** — Intel and Apple silicon
- **Linux**
- **Android** — phones and tablets

Platform-specific builds and release availability will be announced after each target has been validated.

## 🤖 Automation & developer tools

RustyCut is built to support both hands-on editing and programmable workflows:

- **MCP server** for compatible AI assistants and agents.
- **JSON-RPC API** for scripts and external integrations.
- **Command-line tooling** in source builds for automation and development workflows.

Developer setup and API documentation will be published with the source tree.

## 📦 Project status

RustyCut is currently being prepared for its first public source release. Build availability, supported configurations, and release notes will be updated here as they are verified.

## 🛠️ Building from source

Build requirements vary by operating system. The native build uses the Rust toolchain, FFmpeg 7+ development libraries, CMake, and a C++ toolchain. Windows builds additionally require the appropriate MSVC and Windows SDK environment, along with the required FFmpeg and Clang configuration.

Detailed, verified build instructions will be maintained in the repository as the source and release workflows are published.

## 🔗 Project links

- [GitHub Repository](https://github.com/muzel7024-netizen/RustyCut)
- [Report a Bug](https://github.com/muzel7024-netizen/RustyCut/issues)
- [Releases](https://github.com/muzel7024-netizen/RustyCut/releases)

## 🤝 Contributing

Bug reports, ideas, documentation improvements, and code contributions are welcome.

Before opening an issue:
1. Check whether the issue has already been reported.
2. Include your operating system and RustyCut version or commit.
3. Provide clear reproduction steps and expected versus actual behaviour.
4. Remove private media, credentials, and personal information from logs or attachments.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance.

## 🛡️ Security

Please report security vulnerabilities privately rather than posting exploitable details in a public issue. See [SECURITY.md](SECURITY.md).

## ⚖️ Licensing

License terms and third-party notices will be included with the source distribution. When the source tree is added, all applicable license files, copyright notices, and third-party attributions must be retained. Review those files before redistributing source code or binaries.

---

<p align="center">
  <sub>RustyCut · Create without limits. Edit on your own terms.</sub>
</p>
