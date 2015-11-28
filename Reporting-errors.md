# How to report errors

In order for error reports to be helpful and fixable, please provide as much as you can of these below. In case of files, either put them up as a gist, or upload to a service such as pastebin. Don't set expiration timers too short, otherwise the files may not be readable once I find time to fix the error.

## Full traceback

Some awesome configurations display the entire tracebacks, others only the first line. If you are able to capture your screen with the full error message showing (using whatever program you like), a screenshot is acceptable. Otherwise, if only a single line is displayed, the rest of the message can be found in your X session output log.

It's typically located:

* in `$HOME/cache/gdm/session.log`, if using GDM
* in `$HOME/.xsession-errors` otherwise
* in [systemd's session logs](https://bbs.archlinux.org/viewtopic.php?pid=1270301#p1270301)
* look in `/etc/X11/Xsession` for the line that sets `ERRFILE`, this is your session output log (at least on Debian/Ubuntu)

## Attach display diagnostics

* the output of running `xrandr --query --properties`
* the output of running `xdpyinfo -ext all`

## Your modifications to awesome config

If your keybindings differ from the ones in README, or you use another way or script to invoke foggy, please provide that information in the error report.