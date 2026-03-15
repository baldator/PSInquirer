# PSInquirer



![PSInquirer logo](PSInquirer.logo.jpg)

[![GitHub last commit (branch)](https://img.shields.io/github/last-commit/baldator/PSInquirer/main.svg)](https://github.com/baldator/PSInquirer/commits/main)
[![Build Status](https://github.com/baldator/PSInquirer/actions/workflows/ci.yml/badge.svg)](https://github.com/baldator/PSInquirer/actions)
[![PowerShell Gallery](https://img.shields.io/powershellgallery/v/PSInquirer.svg)](https://www.powershellgallery.com/packages/PSInquirer)

A pure-PowerShell module that brings beautiful, interactive CLI prompts to your scripts — inspired by the Node.js [inquirer](https://github.com/SBoudrias/Inquirer.js) package.

---

## Features

- **No external dependencies** — uses only built-in `[System.Console]` APIs.
- **Cross-platform** — works in Windows PowerShell 5.1 (`powershell.exe`) and PowerShell Core 7+ (`pwsh.exe`) on Windows, macOS, and Linux.
- **Clean UI** — hides the cursor while navigating, redraws only what changed, and restores state via `try/finally`.
- **VT/ANSI color** with a graceful fallback to `Write-Host -ForegroundColor` for older terminals.

---

## Installation

Copy (or clone) the `PSInquirer` folder to any directory on your `$env:PSModulePath`, then:

```powershell
Import-Module PSInquirer
```

Or import directly by path:

```powershell
Import-Module ./PSInquirer/PSInquirer.psd1
```

---

## Functions

### `Invoke-PromptList`

Displays an interactive single-choice menu.  The user navigates with **↑ / ↓** and confirms with **Enter**.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `Message` | `String` | ✅ | The question shown above the choices. |
| `Choices` | `String[]` | ✅ | The list of options to choose from. |

#### Returns

`System.String` — the item that was selected by the user.

#### Example

```powershell
Import-Module PSInquirer

$color = Invoke-PromptList -Message "What is your favorite color?" `
                           -Choices @("Red", "Green", "Blue", "Cyan")

Write-Host "You chose: $color"
```

**During interaction** the terminal shows:

```
? What is your favorite color?
  Red
> Green        ← highlighted in Cyan; user navigated here
  Blue
  Cyan
```

**After pressing Enter** the menu is replaced with:

```
? What is your favorite color? Green
```

and `"Green"` is written to the pipeline.

---

## Compatibility Notes

| Host | VT Colors | Fallback |
|------|-----------|---------|
| PowerShell 7+ (any OS) | ✅ ANSI escape sequences | — |
| PowerShell 5.1 + modern terminal (Windows Terminal, ConEmu, VS Code) | ✅ ANSI escape sequences | — |
| PowerShell 5.1 + legacy console (cmd.exe/conhost) | ❌ | `Write-Host -ForegroundColor Cyan/Green` |

---

## License

MIT