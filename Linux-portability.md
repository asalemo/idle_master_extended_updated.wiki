## Current support

The release candidate targets Windows x64. The application uses Windows Forms, .NET Framework 4.8, WMI for orphan-process cleanup and a Windows Steamworks DLL. A Linux desktop release would need a Linux helper and the corresponding native Steamworks library as well as a different UI.

## A staged C# port

A low-risk first step would be to extract badge parsing, scheduling and session validation into a library targeting modern .NET. A small Linux command-line prototype could then validate the native Steam handshake, process lifecycle and clean shutdown on a real Linux Steam client. Once those work, a cross-platform desktop UI such as Avalonia could reuse the same logic. Windows-specific settings, power management and packaging would need platform-specific implementations.

C++ is also viable for a small native helper. Rewriting the entire app would still require replacing the Windows UI and process APIs, and would not shorten Steam's network response or card-drop times. Linux support is a design option and has not been validated for this release.

[Windows Forms overview](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/overview/) · [Avalonia platform support](https://docs.avaloniaui.net/docs/supported-platforms) · [Steamworks API overview](https://partner.steamgames.com/doc/sdk/api)
