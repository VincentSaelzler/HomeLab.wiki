## Ubuntu Installer

Screenshots would have been nice here, but basically went with defaults. Notable config details are below. 

Users

- un: adminvince

Partitioning

- Use LVM
- Leave about 20GB Free (I *think* that makes things easier when increasing disk size later)

Packages

- Security Updates Automatically
- Select OpenSSH Server in meta-packages screen.

## Install Bitcoin

Well that was easy.

```
adminvince@bitcoin0:~$ sudo apt-add-repository ppa:bitcoin/bitcoin
adminvince@bitcoin0:~$ sudo apt update
adminvince@bitcoin0:~$ sudo apt install bitcoind
```

## Create Non-Root User to Use Bitcoin

Now there will be two accounts; `vince` and `adminvince`. This increases security, because `vince` doesn't have `sudo` access.

```
adminvince@bitcoin0:~$ sudo adduser vince
```

## Start Bitcoin, then Test It

Logged in as the unprivileged user now.

Start

```
vince@bitcoin0:~$ bitcoind -daemon
Bitcoin server starting
```

Wait a few minutes, then test

```
vince@bitcoin0:~$ bitcoin-cli getblockcount
228832
```



