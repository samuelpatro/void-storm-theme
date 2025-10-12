# 🌌 Void Storm

A dark, modern Oh My Posh theme inspired by Tokyo Night Storm.

## Preview

![Void Storm Theme](preview.png)

## ✨ Features

- **Git status** with color indicators for changes, ahead/behind commits
- **Language detection**: Node, PHP, Python, Bun
- **Performance metrics**: Execution time (>500ms), memory usage, real-time clock
- **Clean design**: Minimal prompt with transient history

## 📦 Installation

Add to your PowerShell profile (`$PROFILE`):

```powershell
oh-my-posh init pwsh --config 'https://raw.githubusercontent.com/Samuell1/void-storm-theme/master/void_storm.omp.json' | Invoke-Expression
```

Optional - disable yellow command highlighting:
```powershell
Set-PSReadLineOption -Colors @{ Command = 'White' }
```

Then reload:
```powershell
. $PROFILE
```

## 🎨 Color Palette

Tokyo Night Storm inspired with orange username accent.

## 📄 License

MIT
