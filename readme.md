## Install and Setup
Run this command to get the install script and run it, and you should be good to go
```
curl --proto '=https' --tlsv1.2 -fsSL https://raw.githubusercontent.com/DamascusSmith/home-manager/main/setup-home-manager.sh | bash
```
NOTE: This is intended to be used on fresh systems so if you have already installed configurations for programs like nvim you may run into issues

### Making changes
Note your going to want to run;
```
home-manager switch --impure --flake .#wikkenden-home
```

As opposed to:
```
home-manager switch --flake .#wikkenden-home
```

As ```--impure``` allows nix to read ```"$USER"``` and ```"$HOME"``` so that it will adapt no matter the system for installations/setup

## Bitwarden SSH
You are going to want to make sure that you update your bitwarden to the newest version, ensure you go into the application under file>settings>app settings>enable ssh agent

It will not work if you do not do that. Also you may have to re-source bash

## Fixing `libgtk3-nocsd.so.0` LD_PRELOAD Errors

If the terminal repeatedly shows:

```text
ERROR: ld.so: object 'libgtk3-nocsd.so.0' from LD_PRELOAD cannot be preloaded: ignored.
```

the desktop session is exporting an invalid `LD_PRELOAD` value for `gtk3-nocsd`.

This is usually related to X11 session startup scripts, including:

```text
/etc/X11/Xsession.d/70gtk3-nocsd-propagate-LD_PRELOAD
```

That file does not normally create the variable. It preserves an `LD_PRELOAD` value set elsewhere during graphical login.

### Temporarily fix the current terminal

```bash
unset LD_PRELOAD
```

Confirm it is unset:

```bash
echo "${LD_PRELOAD-unset}"
```

### Find where it is configured

```bash
grep -RnsE 'gtk3-nocsd|LD_PRELOAD' \
  /etc/X11/Xsession.d \
  /etc/environment \
  /etc/profile \
  /etc/profile.d \
  ~/.profile \
  ~/.bashrc \
  ~/.config \
  2>/dev/null
```

Check whether the package and library are installed:

```bash
dpkg -l | grep -E 'gtk3-nocsd|libgtk3-nocsd'
ldconfig -p | grep libgtk3-nocsd
```

### Repair the installation

Try reinstalling the package first:

```bash
sudo apt update
sudo apt install --reinstall gtk3-nocsd libgtk3-nocsd0
```

Then fully log out of the graphical desktop and log back in.

### Remove it when it is not needed

`gtk3-nocsd` is not required by the i3 window manager. It only changes how some GTK3 applications handle window decorations.

Remove it through APT instead of manually deleting files:

```bash
sudo apt purge gtk3-nocsd libgtk3-nocsd0
```

Then log out and back in so the old session environment is cleared.

Do not delete only:

```text
/etc/X11/Xsession.d/70gtk3-nocsd-propagate-LD_PRELOAD
```

because it may be owned by the package, and another startup script may still be setting `LD_PRELOAD`.
