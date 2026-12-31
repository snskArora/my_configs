# my_configs (macOS)

## Where the files go

| Config | Path on macOS |
| --- | --- |
| tmux | `~/.config/tmux/tmux.conf` (or `~/.tmux.conf`; use only one) |
| Neovim | `~/.config/nvim/` ([nvim_configs](https://github.com/snskArora/nvim_configs), branch `mac`) |

Run this from the root of this repo. It overwrites an existing `tmux.conf`:

```sh
mkdir -p ~/.config/tmux
cp new.tmux.conf ~/.config/tmux/tmux.conf
```

Reload a running tmux with `tmux source-file ~/.config/tmux/tmux.conf`. Keys removed from the file stay bound until you restart tmux with `tmux kill-server`, which closes all sessions.

## macOS settings

Turn off the Spaces shortcuts, or `Ctrl+Left/Right` never reach tmux:

1. Open System Settings > Keyboard > Keyboard Shortcuts > Mission Control. On macOS 12 or older: System Preferences > Keyboard > Shortcuts > Mission Control.
2. Untick "Move left a space" and "Move right a space". If they are not listed, expand "Mission Control" in the list.
3. Click Done.

You can still switch Spaces with a three or four finger swipe, or from Mission Control.

## iTerm2 settings

| Setting | Value | Needed for |
| --- | --- | --- |
| Profiles > Keys: Left Option key (and Right, if you use it) | `Esc+` | all Option shortcuts |
| Profiles > Keys: Treat option as Alt for special keys like arrows | on | `Option+Shift+arrows` |
| General > Selection: Applications in terminal may access clipboard | on | copying from tmux to the Mac clipboard |

Older iTerm2 versions do not have "Treat option as Alt". If prefix, `Option+Shift+arrows` does nothing in tmux, add these in Profiles > Keys > Key Mappings with the action "Send Escape Sequence":

| Shortcut | Esc+ |
| --- | --- |
| `Option+Shift+Up` | `[1;4A` |
| `Option+Shift+Down` | `[1;4B` |
| `Option+Shift+Right` | `[1;4C` |
| `Option+Shift+Left` | `[1;4D` |

Do not load the "Natural Text Editing" key preset: it turns `Option+Left/Right` into word jumps, so they no longer reach tmux as pane keys.

## tmux shortcuts

The prefix is `Option+q`: press it, let go, then press the next key. Capital letters need Shift.

### Sessions

| Keys | Action |
| --- | --- |
| prefix, `N` | New session, or attach if the name exists |
| prefix, `R` | Rename session |
| prefix, `S` | Choose a session |
| prefix, `K` | Kill session (asks first) |
| prefix, `d` | Detach (tmux default) |

### Windows

| Keys | Action |
| --- | --- |
| prefix, `t` | New window in the current folder |
| prefix, `k` | Kill window (does not ask) |
| `Ctrl+Left` / `Ctrl+Right` | Previous / next window (wraps around) |
| prefix, `1` to `9` | Go to window 1 to 9 (tmux default) |
| prefix, `,` | Rename window (tmux default) |

### Panes

| Keys | Action |
| --- | --- |
| prefix, `s`, `r` | Split right |
| prefix, `s`, `d` | Split down |
| prefix, `s`, `l` | Split left |
| prefix, `s`, `u` | Split up |
| prefix, `s`, `e` | Tile panes evenly |
| `Option+arrows` | Move between panes |
| `Option+z` | Zoom / unzoom pane |
| `Option+x` | Kill pane (does not ask) |

### Resize

These repeat: keep tapping the arrow without pressing the prefix again.

| Keys | Action |
| --- | --- |
| prefix, `Shift+arrows` | Resize by 1 |
| prefix, `Option+arrows` | Resize by 5 (tmux default) |
| prefix, `Option+Shift+arrows` | Resize by 60 |

### Other

| Keys | Action |
| --- | --- |
| prefix, `[` | Scroll / copy mode (tmux default) |
| prefix, `?` | List all key bindings (tmux default) |
| prefix, `Option+q` | Send `Option+q` to the program in the pane |

The mouse is on: click to select a pane, drag a border to resize, scroll for history.
