# Micro Editor Guide

**Modern, intuitive terminal text editor - your Nano replacement**

---

## 🎯 Why Micro?

**Advantages over Nano:**
- ✅ Familiar shortcuts (Ctrl+S, Ctrl+C, Ctrl+V work as expected)
- ✅ Mouse support (click to position cursor)
- ✅ Syntax highlighting (automatic for code files)
- ✅ Multiple cursors (advanced editing)
- ✅ Plugin system (extensible)

**Philosophy:** Works like a desktop editor, runs in terminal

---

## 🚀 Installation

### On Your VPS (Debian)
```bash
# Install Micro
sudo apt install micro

# Or via snap (if available)
sudo snap install micro --classic

# Verify installation
micro --version
```

### On Windows (Optional)
```bash
# Via Scoop package manager
scoop install micro

# Or download from: micro-editor.github.io
```

---

## 📖 Basic Usage

### Opening Files
```bash
# Open existing file
micro filename.txt

# Create new file
micro newfile.md

# Open file at specific line
micro filename.txt:25

# Open multiple files
micro file1.txt file2.md
```

---

## ⌨️ Essential Shortcuts

### File Operations

| Shortcut | Action |
|----------|--------|
| `Ctrl+S` | **Save** file |
| `Ctrl+O` | **Open** file |
| `Ctrl+Q` | **Quit** |
| `Ctrl+E` | **Execute command** (`:` prompt) |

### Editing

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | **Copy** selection |
| `Ctrl+X` | **Cut** selection |
| `Ctrl+V` | **Paste** |
| `Ctrl+K` | **Cut line** (if nothing selected) |
| `Ctrl+D` | **Duplicate line** |
| `Ctrl+Z` | **Undo** |
| `Ctrl+Y` | **Redo** |

### Selection

| Shortcut | Action |
|----------|--------|
| `Ctrl+A` | **Select all** |
| `Shift+Arrow` | **Select text** (like desktop editors) |
| `Alt+Shift+Arrow` | **Select block** (column selection) |
| Click + Drag | **Mouse selection** |

### Navigation

| Shortcut | Action |
|----------|--------|
| `Ctrl+F` | **Find** (search) |
| `Ctrl+N` | **Find next** |
| `Ctrl+P` | **Find previous** |
| `Ctrl+Home` | **Go to start** of file |
| `Ctrl+End` | **Go to end** of file |
| `Ctrl+G` | **Go to line** number |
| `PageUp/PageDown` | Scroll page |

### Advanced

| Shortcut | Action |
|----------|--------|
| `Ctrl+/` | **Toggle comment** (code files) |
| `Ctrl+U` | **Toggle case** (upper/lower) |
| `Tab` | **Indent** selection |
| `Shift+Tab` | **Un-indent** selection |
| `Ctrl+R` | **Find and replace** |

---

## 🖱️ Mouse Support

**Click anywhere** to position cursor

**Double-click** to select word

**Triple-click** to select line

**Click + Drag** to select text

**Right-click** for context menu (paste)

---

## 🎨 Syntax Highlighting

**Automatic for common file types:**
- `.md` - Markdown
- `.py` - Python
- `.js` - JavaScript
- `.json` - JSON
- `.sh` - Bash scripts
- `.yml` / `.yaml` - YAML
- `.conf` - Config files

**No configuration needed!**

---

## 🔧 Useful Commands

### Command Mode (Ctrl+E)

**Type these after pressing `Ctrl+E`:**
```
:quit           # Quit (same as Ctrl+Q)
:save           # Save (same as Ctrl+S)
:set option     # Change setting
:help           # View help
:reload         # Reload file from disk
:replace old new # Replace all occurrences
```

---

## ⚙️ Configuration

### Settings File

**Location:** `~/.config/micro/settings.json`

**Common settings:**
```json
{
    "autoindent": true,
    "tabsize": 4,
    "tabstospaces": true,
    "colorscheme": "monokai",
    "ruler": true,
    "scrollbar": true
}
```

### Change Settings (Runtime)
```bash
# Press Ctrl+E, then type:
set tabsize 2
set colorscheme solarized
set ruler true
```

---

## 🎯 Common Workflows

### Edit Configuration File
```bash
# Open file
micro ~/.bashrc

# Make changes (Ctrl+F to find sections)

# Save
Ctrl+S

# Quit
Ctrl+Q

# Reload in current session
source ~/.bashrc
```

### Edit AIDAN Config
```bash
# Open OpenClaw config
micro ~/.openclaw/openclaw.json

# Use syntax highlighting (automatic for .json)

# Find specific setting
Ctrl+F

# Replace value
Ctrl+R

# Save and quit
Ctrl+S, Ctrl+Q
```

### Quick File Edit
```bash
# One-liner: Edit and save
micro /path/to/file
# (Edit, Ctrl+S, Ctrl+Q)
```

---

## 💡 Pro Tips

### Multiple Cursors

1. **Hold `Alt`** and **click** to add cursor
2. **Type** - all cursors type simultaneously
3. **Esc** to return to single cursor

**Use case:** Edit multiple similar lines at once

### Split View
```bash
# Press Ctrl+E, type:
vsplit filename.txt    # Vertical split
hsplit filename.txt    # Horizontal split

# Navigate splits:
Ctrl+W  # Switch between splits
```

### Macro Recording

1. **Press `Ctrl+U`** to start recording
2. **Perform actions**
3. **Press `Ctrl+U`** again to stop
4. **Press `Ctrl+J`** to replay macro

---

## 🆚 Micro vs Nano vs Vim

| Feature | Micro | Nano | Vim |
|---------|-------|------|-----|
| **Learning curve** | Easy | Easy | Hard |
| **Shortcuts** | Familiar (Ctrl+S) | Custom (^O) | Modal |
| **Mouse support** | ✅ Yes | ❌ No | Limited |
| **Syntax highlighting** | ✅ Automatic | Manual | Manual |
| **Multiple cursors** | ✅ Yes | ❌ No | Plugin |
| **Best for** | General use | Quick edits | Power users |

---

## 🚨 Troubleshooting

### Micro not found
```bash
# Check if installed
which micro

# If not found, install
sudo apt install micro
```

### Colors not showing
```bash
# Check terminal support
echo $TERM

# Set colorscheme manually
micro -colorscheme monokai
```

### Shortcuts not working

**Conflict with terminal:**
- Some terminals intercept Ctrl shortcuts
- Try alternative: `Ctrl+E` then type command
- Example: Instead of `Ctrl+F`, use `Ctrl+E` then `:find`

---

## 📚 Learning Resources

**Built-in help:**
```bash
micro --help           # Command help
Ctrl+E, then: help     # Interactive help
```

**Official site:**
- Homepage: micro-editor.github.io
- Documentation: github.com/zyedidia/micro/tree/master/runtime/help

---

## 🎯 Quick Reference Card

**Most-used shortcuts for AIDAN work:**
```
Save:       Ctrl+S
Quit:       Ctrl+Q
Find:       Ctrl+F
Copy:       Ctrl+C
Paste:      Ctrl+V
Undo:       Ctrl+Z
Select all: Ctrl+A
```

**Remember:** Works like desktop editors!

---

**Related Notes:**
- [[Linux-Commands-Cheatsheet]] - Terminal commands
- [[AIDAN-Setup-Guide]] - References Micro for config editing
- [[AIDAN-Troubleshooting]] - Config file locations

---

**Tags:** #quick-ref #tools #editor #terminal #micro

**Last updated:** 2026-02-16
