## Tmux setup

### Install Tmux

```
check their doc lol
```

### Copy paste `./tmux.conf` to `~/.tmux` folder.

### Install TPM (Tmux Package Manager)

```
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

#### Put these at the very end of `tmux.conf` file.

```
# List of plugins
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-sensible'

# Other examples:
# set -g @plugin 'github_username/plugin_name'
# set -g @plugin 'github_username/plugin_name#branch'
# set -g @plugin 'git@github.com:user/plugin'
# set -g @plugin 'git@bitbucket.com:user/plugin'

# Initialize TMUX plugin manager (keep this line at the very bottom of tmux.conf)
run '~/.tmux/plugins/tpm/tpm'

```

### Open pane in current directory
```
bind - split-window -v -c "#{pane_current_path}"
bind | split-window -h -c "#{pane_current_path}"
```

#### Source `tmux.conf`.

```
tmux source ~/.tmux.conf
```

### Setup `tmux-ressurect` (Restore tmux sessions after reboot) and `tmux-continuum` (Saves the session periodically).

Add this to `tmux.conf` file.

```
set -g @plugin 'tmux-plugins/tmux-resurrect'
set -g @plugin 'tmux-plugins/tmux-continuum'
```

Install the added package by with the shortcut `cmd + a + i`.
