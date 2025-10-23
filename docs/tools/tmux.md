# tmux

Tmux is a terminal multiplexer that allows you to create multiple terminal sessions within a single window. This is especially useful when working on remote systems, such as the car, as it allows you to keep your sessions alive even if your connection drops. Tmux also allows you to split your terminal window into multiple panes, making it easier to monitor multiple processes at once.

We use a tool called `tmuxinator` to manage our tmux sessions. Tmuxinator allows you to define your tmux sessions in a YAML file, making it easy to start and stop your sessions with a single command. The `tmux` and `tmuxinator` commands are different in that `tmux` is the underlying terminal multiplexer, while `tmuxinator` is a tool that helps you manage your tmux sessions. The basics of both are covered below.

## tmux basics

### Starting a tmux session

To start a new tmux session, simply run the command:

```bash
tmux
```

This will create a new tmux session and open a new terminal window within that session.

### tmux modes

Tmux has two main modes: command mode and insert mode.

- Command mode: This is the default mode when you start tmux. In this mode, you can use keyboard shortcuts to control tmux, such as creating new panes, switching between panes, and resizing panes.

- Insert mode: This mode allows you to interact with the terminal as you normally would, typing commands and running programs.

Entering command mode is done by pressing `Ctrl + b` (the default prefix key), followed by another key to perform a specific action. For example, to create a new pane, you would press `Ctrl + b`, followed by `%` to split the window vertically or `"` to split it horizontally.

## tmuxinator basics
