# Users
- This differs from Arch Linux (where the root user is the admin). We need to make a *privileged* user.

Another difference from Arch Linux here. Do `adduser` instead of `useradd -m`.

I tried first with `useradd -m`, but the new user didn't have a correct prompt, and pressing the up arrow didn't work on my shell!
