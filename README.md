# HyperHand

**Give your AI agent a Windows VM it can see, operate and roll back.**

[![Release](https://img.shields.io/github/v/release/n2ns/hyperhand?style=flat&label=Release&color=007ec6)](https://github.com/n2ns/hyperhand/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/n2ns/hyperhand/total?style=flat&label=Downloads&color=2ea44f)](https://github.com/n2ns/hyperhand/releases)
[![License](https://img.shields.io/github/license/n2ns/hyperhand?style=flat&label=License&color=64748b)](https://github.com/n2ns/hyperhand/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/n2ns/hyperhand?style=flat&label=Stars&color=e3b341&logo=github)](#-star-history)

HyperHand is an MCP server for Windows and Hyper-V. Connect Claude Code, Codex or another MCP client to let your agent test installers, operate desktop software, run commands and check the results in a virtual machine.

The host-to-guest connection needs no guest network access, and you do not need to give the AI your guest password. Screenshots, mouse and keyboard input work through Hyper-V, including on sign-in screens and UAC prompts.

[Download](https://github.com/n2ns/hyperhand/releases/latest) · [Quick start](#quick-start) · [User guide](docs/user-guide.md) · [Tool reference](docs/features.md)

For example, after setup, ask your agent:

> In the Win10 VM, create a checkpoint, copy `D:\build\setup.exe` from the host and install it. Open the installed app, take a screenshot and report whether it starts. Then restore the checkpoint.

> [!WARNING]
> HyperHand gives an AI full control of your virtual machines. Use VMs you can afford to lose, and keep checkpoints. Any program on your computer can reach HyperHand's local MCP endpoint, which has no password.

![HyperHand steps through a Windows setup wizard in a guest VM, from the welcome screen to the completion page](docs/images/installer-replay.gif)

*Replay from a Windows 10 VM test. The guest ran the HyperHand installer as a test application. The frames come from keyboard and click captures.*

## What you can use it for

- **Test Windows installers and builds**: copy in a build, click through setup, check that the application opens and restore a checkpoint for the next run.
- **Automate desktop software without an API**: let the agent read buttons and fields through Windows UI Automation, or use screenshots, mouse and keyboard where controls are not exposed.
- **Reproduce bugs from a known starting point**: save a checkpoint before a test, collect screenshots and command output, then restore it to try again.

## Requirements

- A Windows 10 or 11 Pro or Enterprise host with Hyper-V enabled. The release binaries are for x64 Windows.
- An existing Windows VM with a user logged on to the desktop. Sign in manually or configure automatic sign-in after boot; a stored unlock password only unlocks a session that was already signed in.
- Virtual Machine Connection in basic session mode, not enhanced session.
- An MCP client that supports Streamable HTTP, such as Claude Code, Codex or Cursor.

Administrator approval is required to install, update or uninstall HyperHand on the host. Everyday host use does not prompt for UAC; guest applications have their own elevation requirements.

## Quick start

1. **Install HyperHand on the host.** Download `hyperhand-X.Y.Z-windows-amd64-setup.exe` from the [latest release](https://github.com/n2ns/hyperhand/releases/latest), double-click it and follow the wizard. Approve the UAC prompt when installing. HyperHand installs to `%ProgramFiles%\HyperHand`, and its tray icon appears. The [user guide](docs/user-guide.md#1-download) also covers the command-line EXE and ZIP packages.

2. **Connect your AI client.** Run the command for your client:

   Claude Code:

   ```powershell
   claude mcp add --transport http hyperhand http://127.0.0.1:8770/mcp
   ```

   Codex:

   ```powershell
   codex mcp add hyperhand --url http://127.0.0.1:8770/mcp
   ```

   Other clients: add a Streamable HTTP server with the URL `http://127.0.0.1:8770/mcp`. Start a new client session to load the tools.

3. **Connect your VM.** Start it and log on. Ask the AI: "Install the HyperHand agent in Win10." Replace `Win10` with your VM's name. The guest agent starts at every logon from then on.

4. **Check the connection.** Ask the AI to run `vm_doctor` for your VM and report any problems before you try the desktop.

5. **Try a first task.** Ask the AI:

   > In the Win10 VM, open Notepad, type "Hello from HyperHand", save it as `hello.txt` on the guest desktop and take a screenshot of the result.

The [user guide](docs/user-guide.md) covers optional guest setup, updates and troubleshooting.

⭐ If HyperHand helps you test a Windows app in a VM, [star HyperHand on GitHub](https://github.com/n2ns/hyperhand).

## Features

- **Screenshots and UI controls**: inspect the whole desktop or one window, read exposed buttons and fields, and act on them by control reference or image coordinates.
- **Input checks**: actions using observations recheck their targets and reject detected stale coordinates. Raw input remains available for sign-in screens and UAC; it bypasses those freshness checks.
- **Commands and programs**: run PowerShell or cmd in the guest, get output and exit codes, launch desktop applications, and check on long-running background jobs.
- **File transfer**: copy files or folders in either direction. Uploads skip unchanged files; directory mirroring previews changes before applying them.
- **Checkpoints**: create, restore, keep and delete checkpoints. Task cleanup removes temporary checkpoints, with optional automatic cleanup via [client hooks](docs/hooks/).
- **Desktop readiness**: wait for the guest agent and an unlocked session. Unlock an already signed-in session using a password stored in Windows Credential Manager on the host, without returning it to the AI.

See the [tool reference](docs/features.md) for exact behavior.

## How it works

HyperHand has two executables and three roles:

- **`hyperhand.exe`**, an ordinary tray program on the host. It serves MCP at `http://127.0.0.1:8770/mcp`.
- **`HyperHandService`**, the same executable running as a Windows service under its own dedicated account. It performs the Hyper-V operations, so you do not need to be a Hyper-V administrator.
- **`hyperhand-agent.exe`**, a small tray program inside the guest. It runs commands, starts programs, transfers files and reads windows and controls in the logged-on user's session.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.svg">
  <img alt="HyperHand architecture: an MCP client talks to the ordinary host tray, which delegates Hyper-V control and the guest socket connection to HyperHandService" src="docs/images/architecture.svg">
</picture>

## Known limitations

- The agent install command is typed through the Hyper-V keyboard, which sends the characters themselves, so the guest's keyboard layout and input method do not matter in the tested setups (US, German and French layouts and Microsoft Pinyin on Windows 10 22H2). Japanese and Korean input methods and Windows 11 guests have not been tested; installing the agent by hand avoids typing.
- HyperHand cannot sign a user in at the sign-in screen after a cold boot; use automatic sign-in. It can unlock a session that Windows locked later. The unlock password must be ASCII; store the PIN if the lock screen asks for one.
- Screenshots and input act on the VM console, so they do not reach a remote desktop or enhanced session.
- Commands that run as administrator need the guest's UAC set to elevate without prompting; otherwise the UAC prompt waits in the guest.
- Programs that draw their own controls show no buttons or fields to read; the AI then works from the screenshot alone.
- Deleting a checkpoint merges its disk changes, which can take minutes.
- Tested with Windows 10 guests at 1920 x 1080 in a basic console session, with AutoCAD 2015 as the main desktop application. Multiple monitors, non-default DPI and network remote desktop sessions have not been tested.

## Privacy and security

HyperHand sends no telemetry and makes no outbound internet connections. The host and the guest talk over Hyper-V sockets. Your MCP client receives screenshots and tool results; whether it sends them to a model provider depends on that client's configuration.

The MCP endpoint listens only on `127.0.0.1` and needs no authentication by design: it serves the AI clients on your own computer, and any program there can use it to control your VMs. Unlock passwords are stored in Windows Credential Manager and are never returned to the AI. Details in [Privacy](docs/privacy.md).

## Uninstall

Uninstall the guest agent first, then the host: run `%LOCALAPPDATA%\HyperHand\hyperhand-agent.exe uninstall` inside each guest, then `hyperhand.exe uninstall` on the host, and remove the server from your MCP client. See [Uninstalling](docs/user-guide.md#uninstalling).

## Documentation

- [User guide](docs/user-guide.md): installation step by step, the tool list, updating, uninstalling and troubleshooting.
- [Features](docs/features.md): the exact behavior of every tool.
- [Building HyperHand](docs/building.md): building from source, testing, development installs and releasing.
- [Privacy](docs/privacy.md): what is stored and what goes over the wire.
- [Python client](client/README.md): calling HyperHand from scripts without an MCP client.
- [Changelog](CHANGELOG.md)

## More from N2NS Lab

- [N2N Nexus](https://github.com/n2ns/n2n-nexus) — Connect AI coding sessions so they can exchange messages and delegate work across machines.

## ⭐ Star History

<a href="https://www.star-history.com/#n2ns/hyperhand&amp;Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=n2ns/hyperhand&amp;type=Date&amp;theme=dark">
    <img src="https://api.star-history.com/svg?repos=n2ns/hyperhand&amp;type=Date" alt="HyperHand Star History" width="100%">
  </picture>
</a>

## License

HyperHand is released under the [Apache License 2.0](LICENSE).

## Disclaimer

HyperHand is an independent project, not affiliated with or endorsed by Microsoft or Anthropic. Hyper-V and Windows are trademarks of Microsoft.

---

Built by [N2NS Lab](https://n2ns.com).
