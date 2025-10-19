# Terminal and Shell

Have you ever wondered about the difference between a terminal and a shell? While they are closely related and often used interchangeably, they actually refer to different components of the command-line interface experience.

- Terminal (or terminal emulator): A terminal is an application that provides a text-based interface for interacting with the computer. Historically, "terminals" were physical devices (keyboard + display) that connected to a computer. Today, a terminal emulator is a program (like the Linux Terminal program, iTerm2, or Windows Terminal) that emulates this behavior in a window. The terminal provides input and output — it shows text and sends keystrokes to the running program.

- Shell: A shell is a command-line interpreter program that runs inside the terminal. The shell reads commands you type, interprets them, and runs programs. Common shells include bash, zsh, fish, and PowerShell. The shell provides features like command history, tab completion, scripting, and job control.

In short: the terminal is the window/application; the shell is the program running inside that window which interprets your commands.

## Set up a terminal

Depending on your operating system, the terminal may vary:

- On macOS, the built-in Terminal app works fine, but many people prefer [iterm2.com](https://iterm2.com/)
- On Windows, the recommended terminal program is [Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701?hl=en-US&gl=US)
    - You may also need to enable the "OpenSSH Client" optional feature. See [Microsoft's documentation](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=powershell&pivots=windows-11#install-openssh-server--client) for details.
- On Linux, a built-in terminal emulator provided by your desktop environment (gnome-terminal, konsole, xterm, etc.) can be used. The [terminator](https://gnome-terminator.org/) terminal emulator is an excellent choice. It can be installed with `sudo apt install terminator`.

## Why it matters for SSH and tooling

- SSH is a protocol and client program that connects your local terminal to a remote shell on another machine. When you run `ssh orin03`, your terminal is connected over the network to a shell session on that remote host.
- Some features (like agent forwarding or interactive editors) depend on both the terminal emulator and the shell configuration working together, so it's useful to know which shell you're using when following guides.
