## Set up Correct Mirrors

This page is helpful to get a list of mirrors: https://www.archlinux.org/mirrorlist/

I didn't do any speed testing;I just chose the first 5 from the USA. When I left at the default after install (*all* mirrors were uncommented), I ran into 404 issues.

```
# nano /etc/pacman.d/mirrorlist

## United States
Server = http://mirrors.acm.wpi.edu/archlinux/$repo/os/$arch
Server = http://mirrors.advancedhosters.com/archlinux/$repo/os/$arch
Server = http://mirrors.aggregate.org/archlinux/$repo/os/$arch
Server = http://ca.us.mirror.archlinux-br.org/$repo/os/$arch
Server = http://il.us.mirror.archlinux-br.org/$repo/os/$arch
Server = http://archlinux.surlyjake.com/archlinux/$repo/os/$arch
```

Refresh all packages to make sure it worked.

```
# pacman -Syu
```

## Install SSH Server

Install `openssh` and configure to start on boot.

```
# pacman -S openssh
# systemctl enable sshd.socket
```

Tweak configuration file (for now). Once more hardening is in place, this will be set back to disallow PW based login.

```
# nano /etc/ssh/sshd_config

#PermitRootLogin prohibit-password
PermitRootLogin yes
```

Restart SSH.

```
# systemctl restart sshd.socket
```

## Install Docker (and Docker-Compose)

```
# pacman -Syu docker docker-compose
```

## Create Non-Root User to Run Docker

Add user (`-m` means use defaults in terms of home dir, permissions, etc.)

```
# useradd -m vince
# passwd vince
```

Confirm the docker group exists (credit to someone at StackOverflow for this)

```
# cut -d: -f1 /etc/group | sort
...
disk
docker
floppy
...
```

Add user to docker group. **This effectively grants root privilege to the non-root user.**

```
# usermod -aG docker vince
```

## Test that Docker Works

This is done as the **non-root** user!

```
$ docker run hello-world
...
Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```