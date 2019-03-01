The machines we have the lab are

* meitner (IP address ends in 151)
* rubin   (IP address ends in 107)

Note, to log into these machines, which are on the Tufts internel network, you need to be on the Tufts VPN. (Info to connect to the VPN is [here](https://access.tufts.edu/vpn).)

The way you can log into the machine differs in two ways depending on if you want (1) just a command line terminal and (2) if you want a GUI. Also, the tools you use differ depending on if you are using Windows, OS X, or Linux.

We'll cover the cases we most often use.  If you have a case not covered, let me know. (But consider installing/using Linux! :))

# Linux

## Logging in via a terminal

Open a terminal on your local machine using `CRTL+ALT+T`.

We log in via `ssh`.

    ssh -XY [username]@[ipaddress]

You'll get a prompt for your password. That's it. Of the flags given (`-XY`), the `X` flag means that any program you run in the command line terminal that launches a GUI window will be allowed to pass that window to your local machine and display it.

## Logging into a VNC session for when you want a GUI.

(to do)

# OS X

## Terminal

OS X, being Unix-based, is close to the Linux instructions. Just open the terminal program and follow the Linux instructions above.

## VNC

# Windows

## Terminal

There are two options. Install a program that can let you connect to the lab machine via `ssh`. Or install the ubuntu command line program. The latter gives you a terminal that allows you to log in with the same linux instructions.

## VNC

