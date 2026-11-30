# 1. Installation

**Fedora:**

```
sudo dnf install mc
```

**Kali / Ubuntu / Debian:**

```
sudo apt install mc
```

**Arch Linux:**

```
sudo pacman -S mc
```

run:

```
mc
```
#  2. Keyboard Shortcuts

| Shortcut | Action                 |
| -------- | ---------------------- |
| Ctrl + O | Toggle terminal        |
| Alt + T  | Change listing mode    |
| Alt + .  | Toggle hidden files    |
| Alt + C  | Quick directory change |
| Alt + H  | Command history        |

## 3. Remote File Management over SSH

Open the menu:

`F9 → Right → Shell link`

Enter:

```text
ops@192.168.8.200
```

Alternatively, use the MC command line:

```bash
cd sh://ops@192.168.8.200/
```

MC uses the FISH protocol over SSH for Shell links.