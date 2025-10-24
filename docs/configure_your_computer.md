# Configure Your Computer

This section provides instructions on how to set up your computer for development and interaction with the Autonomous Driving Platform. It covers essential tools and configurations needed to work effectively with the platform.

## Install Essential Tools

- [Vim](tools/vim.md): A powerful text editor that is widely used in programming and system administration.
- [WireGuard](tools/wireguard.md): A modern VPN solution that allows you to securely connect to the FRI network from anywhere.
- [SSH](tools/ssh.md): A secure protocol for connecting to remote machines, essential for accessing your robot car remotely.

## Setup Your Hosts File

> For more details on networking concepts, refer to the [Networking Basics](tools/networking.md) guide.

Edit your computer's `/etc/hosts` file and add the lines:

```
10.1.0.101   orin01
10.1.0.102   orin02
10.1.0.103   orin03
10.1.0.104   orin04
10.1.0.105   orin05
10.1.0.106   orin06
10.1.0.107   orin07
10.1.0.108   orin08
10.1.0.109   orin09
10.1.0.110   orin10
10.1.0.111   orin11
10.1.0.112   orin12
10.1.0.113   orin13
10.1.0.114   orin14
```