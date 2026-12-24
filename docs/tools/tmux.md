# tmux

`tmux` is a terminal multiplexer that lets you run multiple terminal panes inside a single SSH session and keep them alive even if your network connection drops.

[Airfield](airfield.md) uses `tmux` (via `tmuxinator` under the hood) whenever you launch a **plan** with `airfield project up <plan>`, opening one pane per ROS 2 node or tool.

## Common `tmux` Commands & Shortcuts

### Starting and Attaching to Sessions

```bash
tmux                       # start a new standalone tmux session
tmux ls                    # list running sessions
tmux attach -t <name>      # reattach to a running session (e.g., navstack or teleop)
```

### Keyboard Shortcuts

`tmux` commands start with the prefix key **`Ctrl-b`**, followed by a second key:

| Shortcut | Action |
|---|---|
| `Ctrl-b` then `%` | Split pane vertically (side by side) |
| `Ctrl-b` then `"` | Split pane horizontally (top and bottom) |
| `Ctrl-b` then Arrow key | Move focus between panes |
| `Ctrl-b` then `z` | Zoom / unzoom the active pane |
| `Ctrl-b` then `d` | Detach from the session (leaves processes running) |
| `Ctrl-b` then `[` | Enter scroll/copy mode (`q` to exit) |

### Enabling Mouse Support

Add this line to `~/.tmux.conf` to click between panes, resize them, and scroll with your mouse wheel:

```bash
set -g mouse on
```

## Working with Airfield Plans

The workspace defines multi-pane sessions as **Airfield plans** under `~/roboracer_ws/plans/` (for example `teleop.yaml`, `record_map.yaml`, `navstack.yaml`, and `rl_ppo.yaml`):

```bash
cd ~/roboracer_ws
airfield project up teleop
airfield project down
```

> Always stop an Airfield plan with `airfield project down` (or `scripts/down`) rather than killing the `tmux` server, so all per-package containers shut down cleanly and release hardware devices. See [Launching and stopping](airfield.md#launching-and-stopping) and [Create a Plan](https://airfield.io/docs/create-plan/) to write your own plan.
