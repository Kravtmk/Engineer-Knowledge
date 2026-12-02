
#linux #devops #tools #terminal #ssh

## Installation

Fedora:

```bash
sudo dnf install tmux
```

Ubuntu / Debian:

```bash
sudo apt install tmux
```

Arch Linux:

```bash
sudo pacman -S tmux
```

## Session management

| Command | Description |
|---|---|
| `tmux` | Create an automatically named session |
| `tmux new -s work` | Create a named session |
| `tmux new -ds pentest` | Create a detached session |
| `tmux ls` | List sessions |
| `tmux attach -t work` | Attach to a session |
| `tmux a -t work` | Short form of attach |
| `tmux switch-client -t work` | Switch session from inside tmux |
| `tmux kill-session -t work` | Terminate a specific session |
| `tmux kill-server` | Terminate all sessions on the current tmux server |

## Keyboard shortcuts

Default prefix: `Ctrl+B`

### Sessions

| Shortcut | Action |
|---|---|
| `Ctrl+B → d` | Detach session |
| `Ctrl+B → s` | Select session |
| `Ctrl+B → $` | Rename session |

### Windows

| Shortcut | Action |
|---|---|
| `Ctrl+B → c` | Create window |
| `Ctrl+B → n` | Next window |
| `Ctrl+B → p` | Previous window |
| `Ctrl+B → w` | Select window |
| `Ctrl+B → ,` | Rename window |
| `Ctrl+B → &` | Kill window (confirmation) |

### Panes

| Shortcut | Action |
|---|---|
| `Ctrl+B → %` | Split left/right |
| `Ctrl+B → "` | Split top/bottom |
| `Ctrl+B → Arrow` | Select pane |
| `Ctrl+B → z` | Toggle pane zoom |
| `Ctrl+B → x` | Kill pane (confirmation) |
| `Ctrl+B → Space` | Cycle layouts |
| `exit` | Exit the current shell |

### History and help

| Shortcut | Action |
|---|---|
| `Ctrl+B → [` | Enter copy mode |
| `q` | Exit copy mode |
| `Ctrl+B → ?` | List key bindings |

## Remote session (SSH)

```bash
ssh node0
tmux new -s work
```

Detach: `Ctrl+B → d`

Reconnect:

```bash
ssh node0
tmux attach -t work
```

## Configuration

`~/.tmux.conf`

```tmux
set -g mouse on
set -g history-limit 50000
```

```bash
tmux source-file ~/.tmux.conf
```
