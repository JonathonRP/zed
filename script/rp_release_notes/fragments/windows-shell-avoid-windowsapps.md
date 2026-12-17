## Non-WindowsApps Windows system shell resolution

On Windows, Zed's default system shell resolution (`crates/util/src/shell.rs`)
now avoids MSIX `WindowsApps` execution aliases (such as
`%LOCALAPPDATA%\Microsoft\WindowsApps\pwsh.exe`), which can fail with
`os error 1920` when spawning Copilot CLI, ACP external agents, and terminals.
Zed still uses classic non-WindowsApps PowerShell 7 installations when present
and otherwise falls back to Windows PowerShell 5.1
(`%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe`) or `cmd.exe`.
