# FluxDrop — Engineering case study

## Context

Users need to transform files on their desktop while keeping processing on the device. FluxDrop provides a native interface for file operations on macOS and Windows.

## Approach

The macOS app uses SwiftUI and AppKit. The Windows app uses C# and WPF. Each platform has its own processing engine. A separate Astro and TypeScript website presents the project and development downloads.

The platform-specific interfaces allow each desktop app to use its native windowing conventions. Development builds are documented separately for each operating system.

## Product evidence

![Windows development build](../apps/web/public/images/windows-main.png)

- [Windows widget](../apps/web/public/images/windows-widget.png)
- [Visual walkthrough · 6 seconds](media/visual-walkthrough.mp4)
- [Project website](https://fluxdrop-ruby.vercel.app/)
- [Development downloads](https://fluxdrop-ruby.vercel.app/descarga/)

[Development installers · v0.4 prerelease](https://github.com/Juanexgo/FluxDrop-Releases/releases/tag/v0.4-installers)

## Outcome and current scope

The repository contains the native applications and website. The screenshots show the Windows development build. The README and distribution documentation describe current platform limitations and release readiness.

## Technologies

SwiftUI, AppKit, C#, WPF, Astro, TypeScript, FFmpeg
