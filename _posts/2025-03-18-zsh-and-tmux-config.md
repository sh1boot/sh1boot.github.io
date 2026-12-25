---
last_modified_at: 2025-10-22 05:13:47 +0000 # 81bca8a stty-size-for-zsh
layout: post
title: My tmux and zsh configuration
redirect_from:
    - /drafts/zsh-and-tmux-config/
opening:
  image: /images/homer_car.png
  alt: Me in my pimped-out shell
  caption: Me in my pimped-out shell
---
Here's a list of things I have in my [tmux][] and [zsh][]
configurations, which might offer some inspiration to others.

* TOC
{:toc}

## zsh configuration

Here's some of my `~/.zshrc`:

```zsh
stty size >/dev/null
local _ESC=$'\E'
local _BEL=$'\a'

function win_title() {
  local title="$(tr -d '[:cntrl:]' <<< "$1")"
  print -nr "${_ESC}]0;${title}${_BEL}"
}

function precmd() {
  # clean up the terminal state
  stty sane ; print -nr "${_ESC}[?1000l${_ESC}[?1001l${_ESC}[?1002l${_ESC}[?1003l${_ESC}[?1004l${_ESC}[?2001l${_ESC}[?2002l${_ESC}[?2003l${_ESC}[?9l${_ESC}[0m${_ESC}[2K"
  # change window title to current working directory
  win_title "$(print -P '%~')"
}

function preexec() {
  # clean up the terminal state
  print -nr "${_ESC}[0m${_ESC}[2K"
  # change window title to current command line
  local cmdline="$2"
  [[ "$cmdline" == "fg" ]] && cmdline="${jobtexts[%+]}"
  win_title "$cmdline"
}

function githead() {
  local gitdir="${1:a}"
  until [[ -e "$gitdir/.git" ]]; do
    local updir="${gitdir%/*}"
    [[ "$updir" == "$gitdir" ]] && return 1
    gitdir="$updir"
  done
  gitdir="$gitdir/.git"
  {
    local gitdir_link
    gitdir_link="$(<"$gitdir")" && gitdir="${gitdir_link#gitdir: }"
    local hash="$(<"$gitdir/HEAD")"
    if [[ "$hash" == ref:* ]]; then
      local ref="${hash#* }"
      local gitdir_relative=$(<"$gitdir/commondir") && gitdir="$gitdir/$gitdir_relative"
      hash="$(<"$gitdir/$ref")" || hash="$(git rev-parse --short HEAD)"
    fi
  } 2> /dev/null
  print -r "${hash:+ ${hash:0:12}}"
  return 0
}

# Redraw prompt before issuing commands
#SCROLLBACK_PROMPT="%F{23}%K{white}%S%*%v%s%K{17}%F{white} %B%2~$ %b%{${_ESC}[3m%}"
SCROLLBACK_PROMPT="%F{23}🭮%K{white}%S%*%v%s%K{17}🭬%F{white} %B%2~$ %b%{${_ESC}[3m%}"
SCROLLBACK_PS2="%K{17}%B${PS2} %b"
SCROLLBACK_PS3="%K{17}%B${PS3} %b"
SCROLLBACK_PS4="%K{17}%B${PS4} %b"
function set-scrollback-prompt() {
    psvar[1]="$(githead .)"
    PROMPT="$SCROLLBACK_PROMPT" \
            PS2="$SCROLLBACK_PS2" \
            PS3="$SCROLLBACK_PS3" \
            PS4="$SCROLLBACK_PS4" \
            zle reset-prompt
    zle .accept-line
}
zle -N accept-line set-scrollback-prompt

autoload -Uz promptinit
promptinit
prompt adam1

autoload -Uz compinit
compinit

# Use emacs keybindings even when EDITOR is set to vi
bindkey -e
bindkey "^[[1;5C" forward-word
bindkey "^[[1;5D" backward-word

setopt HIST_IGNORE_ALL_DUPS
setopt HIST_IGNORE_SPACE
setopt INC_APPEND_HISTORY
setopt COMPLETE_IN_WORD

KEYTIMEOUT=1000
function noop() {:}
zle -N noop
bindkey '^X' noop
bindkey '\e' redisplay
bindkey '\e[' noop
bindkey '\e[1' noop
bindkey '\e[1;' noop
bindkey '\e[1;5' noop
bindkey '\e[2' noop
bindkey '\e[20' noop
bindkey '\e[200' noop
bindkey '\e[3' noop
bindkey '\e[4' noop
bindkey '\e[O' noop

quoted-insert-timeout() {
  local char
  local orig_rbuffer="$RBUFFER"
  RBUFFER="^$RBUFFER"
  zle -R

  if read -k 1 -t 1 char </dev/tty; then
    RBUFFER="$orig_rbuffer"
    LBUFFER+="$char"
  else
    RBUFFER="$orig_rbuffer"
  fi
}
zle -N quoted-insert-timeout
bindkey '^V' quoted-insert-timeout
bindkey '^X\e[200~' bracketed-paste
bindkey '\e\e[200~' bracketed-paste

export LANG=en_GB.UTF-8
export LESSCHARSET=utf-8
export LC_COLLATE=POSIX
export VISUAL=nvim
export EDITOR=nvim

PATH="$HOME/bin:$HOME/.venv/bin:${PATH//$HOME\/bin:}"

alias ls="ls --color=auto"
alias grep="grep --color=auto"
```

### Getting aligned on the correct terminal size

Sometimes when I connect from a terminal emulator in a weird state,
everytihng gets the wrong idea about the size of the window.  Running a
command which makes the right query gets everyone on the same page, and
`stty` is a good candidate:

```zsh
stty size >/dev/null
```

I used to use `resize` but that's part of an X11 package and not always
available.

### Setting window title from path or command

I set the window title from zsh to reflect either the current working
directory or the currently-running command.  So the tabs in the status
bar can be rendered accordingly.

```zsh
local _ESC=$'\E'
local _BEL=$'\a'

function win_title() {
  local title="$(tr -d '[:cntrl:]' <<< "$1")"
  print -nr "${_ESC}]0;${title}${_BEL}"
}
```

Control code handling is a bit messy.  I put them in variables to stop
them from being interpreted at the wrong time: either being expanded
after `${title}` is expanded, so that any escapes inside of `${title}`
are also expanded, or when the function is defined, so that when I list
function definitions they send stray escape sequences to the terminal
(which I don't appreciate).

There might (must!) be a better way, but what I have seems stable so
far, and only slightly unprintable.

So this call goes in `precmd()`:

```zsh
  win_title "$(print -P '%~')"
```

And this call goes in `prexec()`:

```zsh
  local cmdline="$2"
  [[ "$cmdline" == "fg" ]] && cmdline="${jobtexts[%+]}"
  win_title "$cmdline"
```

I got tired of all my windows ending up being titled `fg`, so I included
a fixup for that.

### Resetting terminal state after commands

This in `precmd()`:

```zsh
  stty sane ; print -nr "${_ESC}[?1000l${_ESC}[?1001l${_ESC}[?1002l${_ESC}[?1003l${_ESC}[?1004l${_ESC}[?2001l${_ESC}[?2002l${_ESC}[?2003l${_ESC}[?9l${_ESC}[0m${_ESC}[2K"
```

It restores the terminal to a comparatively usable state after each
command, in case something crashes in an ugly state.  It stops things like mouse
movement spamming the input with control codes.

### get current git hash faster

Putting the output of another command in a shell prompt can be a bit
laggy on slow machines, and git is no exception.  Performance can be
improved by implementing the same functionality inside zsh itself,
despite that implementation being interpreted code:

```zsh
function githead() {
  local gitdir="${1:a}"
  until [[ -e "$gitdir/.git" ]]; do
    local updir="${gitdir%/*}"
    [[ "$updir" == "$gitdir" ]] && return 1
    gitdir="$updir"
  done
  gitdir="$gitdir/.git"
  {
    local gitdir_link
    gitdir_link="$(<"$gitdir")" && gitdir="${gitdir_link#gitdir: }"
    local hash="$(<"$gitdir/HEAD")"
    if [[ "$hash" == ref:* ]]; then
      local ref="${hash#* }"
      local gitdir_relative=$(<"$gitdir/commondir") && gitdir="$gitdir/$gitdir_relative"
      hash="$(<"$gitdir/$ref")" || hash="$(git rev-parse --short HEAD)"
    fi
  } 2> /dev/null
  print -r "${hash:+ ${hash:0:12}}"
  return 0
}
```

Here, we iterate up the tree by cutting off directory names until we
find a `.git` directory (or file).  If it's a file, then the content of
that file should point inside the actual git directory (these files are
created by `git worktree`).  Get the content of the file `HEAD`, and if
that contains `ref:` then go look up the actual hash in the refs folder
(which is actually in the root of the git directory, not the worktree
subdirectory).

If the ref is not there then it's probably a packed ref, so just give up
and hand off to the external command line tool instead, because it's
probably not going to be efficient parsing packed refs in this function.

### Changing the appearance of prompts in scrollback

The prompt that makes sense for interactive line editing and current
status, or whatever, isn't always the best context thing to have filling
up your scrollback.

So you can ask zsh, just before executing a command, to change the
prompt settings and have zsh redraw the prompt, and then go ahead and
execute the command.

I take the opportunity to set a non-default background colour so that
when I'm perusing scrollback I get a clear boundary between output from
different commands.

```zsh
#SCROLLBACK_PROMPT="%F{23}%K{white}%S%*%v%s%K{19}%F{white} %B%2~$ %b%{${_ESC}[3m%}"
SCROLLBACK_PROMPT="%F{23}🭮%K{white}%S%*%v%s%K{17}🭬%F{white} %B%2~$ %b%{${_ESC}[3m%}"
SCROLLBACK_PS2="%K{17}%B${PS2} %b"
SCROLLBACK_PS3="%K{17}%B${PS3} %b"
SCROLLBACK_PS4="%K{17}%B${PS4} %b"
function set-scrollback-prompt() {
    psvar[1]="$(githead .)"
    PROMPT="$SCROLLBACK_PROMPT" \
            PS2="$SCROLLBACK_PS2" \
            PS3="$SCROLLBACK_PS3" \
            PS4="$SCROLLBACK_PS4" \
            zle reset-prompt
    zle .accept-line
}
zle -N accept-line set-scrollback-prompt
```

What this does is temporarily set up a bunch of alternate prompts while
calling `zle reset-prompt`, which will cause the prompt and text input
to be redrawn in the styles given by `SCROLLBACK_\*`.  Then it goes on
to call the standard accept-line function.

This can cause the output colour to end up as something other than the
default, which can be fixed up in `preexec()`:

```zsh
  print -nr "${_ESC}[0m${_ESC}[2K"
```

The `%v` part of the prompt prints what is saved with `psvar[1]="..."`,
which in this case is the current git commit hash (as collected in the
previous section).  This is helpful so that you have a record of what
commit the tree was at when a test was run, so that you can find it
again if you want to reproduce that result.  Provided you don't have
local edits.  The information is collected in `preexec()` to be up to
date, even if the state was changed in another window while this one
idled.

### Fixing zsh's incomplete key sequence handling

A not-enjoyable feature of zsh is that if it has a key binding like `abcde` and
you type `abcd`, it'll sit there and wait for `e` indefinitely.  If you then
press another key that is not `e` it'll beep at you, and throw it all away.

Consequently if you type `abcd` and then hit a key that emits an escape
sequence, like arrow keys or if you paste into the terminal with bracketed paste
enabled, it'll discard the leading escape and dump the rest of the escape
sequence (and pasted text) raw into the buffer as if you typed it by hand.

Of course you don't bind `abcde` to anything, but there are other bindings
present by default which have the same effect.  Eg., ^V, ^X, and many things
beginning with escape.  To ensure that any incomplete prefix does bail out you
have to bind them all to something:

```zsh
KEYTIMEOUT=1000
function noop() {:}
zle -N noop
bindkey '^X' noop
bindkey '\e' redisplay
bindkey '\e[' noop
bindkey '\e[1' noop
bindkey '\e[1;' noop
bindkey '\e[1;5' noop
bindkey '\e[2' noop
bindkey '\e[20' noop
bindkey '\e[200' noop
bindkey '\e[3' noop
bindkey '\e[4' noop
bindkey '\e[O' noop
```

And then there's the problem of ^V, which deliberately eats the next character.

```zsh
quoted-insert-timeout() {
  local char
  local orig_rbuffer="$RBUFFER"
  RBUFFER="^$RBUFFER"
  zle -R

  if read -k 1 -t 1 char </dev/tty; then
    RBUFFER="$orig_rbuffer"
    LBUFFER+="$char"
  else
    RBUFFER="$orig_rbuffer"
  fi
}
zle -N quoted-insert-timeout
bindkey '^V' quoted-insert-timeout
```

And, belt-and-braces, ensuring that bracketed paste is more robust:

```zsh
bindkey '^X\e[200~' bracketed-paste
bindkey '\e\e[200~' bracketed-paste
```

### Predictable sorting

One thing I cannot bear is sorting things and _still_ not knowing where
something is, because i18n has decided that some characters don't count, or need
to appear in a different places depending on the language, or that two
characters are equivalent so the order can be inconsistent.  Stop that.  It's
nonsense!

```zsh
export LC_COLLATE=POSIX
```

## tmux configuration

Here's some of my `~/.config/tmux/tmux.conf`:

```conf
# If a pane dies by signal (like OOM kill!) don't close it automatically.
set -g remain-on-exit failed
set-hook -g pane-died 'if -F "#{==:#{pane_dead_signal},}" "kill-pane"'

set-window-option -g mode-keys vi
set-window-option -g mouse on
set -g set-titles on
set -g set-titles-string "tmux:#{session_alerts}:#S:#I #T"

set -g @status_tint "#330066"
set -g @tab_length "16"

set-hook -g session-created 'run-shell "tmux set -t #D @status_tint \"##$(echo "#h#S" | sha1sum | cut -c-6 | tr a-f 2-7)\""'

set -g @git_summary "#(~/.config/scripts/gitsummary.sh #{pane_current_path})"
set -g @git_state "#[bg=red fg=white]#(~/.config/scripts/gitstate.sh #{pane_current_path})#[default]"

set -g @term_idle "#{==:#{pane_current_command},zsh}"

set -g status-left-length 50
set -g status-left " #S#{E:@git_summary}#{E:@git_state}#[default fg=#{@status_tint} reverse]🭐"
set -g status-right "#[fg=#{@status_tint} reverse] 🭅#[default]#{s|/dev/||:pane_tty} "

set -g status-style "bg=#77aa66 fg=black"
set -g window-status-style "#{E:status-style}"
set -g window-status-current-style "bg=#66aaff fg=black"

set -g @tab_state "#[bg=#{@status_tint} fg=white] #{p1:window_flags}#I#[default]"
#set -g @tab_left "#[default fg=#{@status_tint} reverse]#[default]"
set -g @tab_left "#[default fg=#{@status_tint} reverse]🭮#[default]"
set -g @tab_title "#[#{?#{E:@term_idle},italics,}]#{=/#{?#{E:@term_idle},-,}#{@tab_length}/…:pane_title}"
#set -g @tab_right "#[default fg=#{@status_tint} reverse fill=#{@status_tint}]"
set -g @tab_right "#[default fg=#{@status_tint} reverse fill=#{@status_tint}]🭬"

set -g window-status-format "#{E:@tab_state}#{E:@tab_left}#{E:@tab_title}#{E:@tab_right}"
set -g window-status-current-format "#{E:window-status-format}"
set -g window-status-separator ""

bind -n MouseDown1StatusLeft choose-tree -s

bind '"' split-window -c "#{pane_current_path}"
bind % split-window -h -c "#{pane_current_path}"
bind c new-window -c "#{pane_current_path}"

source-file mouse.conf
```

Refer to the [tmux format strings][] documentation for details, but what
follows is a brief description of each part.

### Catching crashed shells

Sometimes something I'm running will be OOM killed, and a fun thing about that
is that it usually kills zsh along with it.  When zsh goes tmux closes the pane.
There's `remain-on-exit failed` but that's any non-zero exit code, which is too
noisy.  The trick is to hold on to the pane only if it died with an unhandled
signal.

```conf
set -g remain-on-exit failed
set-hook -g pane-died 'if -F "#{==:#{pane_dead_signal},}" "kill-pane"'
```

### User options in tmux

So 'user options' are a thing, where any option name beginning with `@` is
available for personal use:

```conf
set -g @status_tint "#330066"
set -g @tab_length "16"
```

These are expanded in other places using `#{@tab_length}`.  If the option
contains more to expand, it can be referenced with, eg., `#{E:@term_idle}`.

### Unique, per-session status bar colours

To take the hash of the host and session names, and cut that down to six
hex digits to make a random colour on a per-session basis:

```conf
set-hook -g session-created 'run-shell "tmux set -t #D @status_tint \"##$(echo "#h#S" | sha1sum | cut -c-6 | tr a-f 2-7)\""'
```

### Git information in tmux status bar

I prefer my git status in my tmux status bar.  Mostly because the handling of
slow commands is better in tmux than in the shell, but also because it's still
relevant not just at the prompt but also while I'm editing files or whatever.

```conf
set -g @git_summary "#(~/.config/scripts/gitsummary.sh #{pane_current_path})"
```

And that script looks like:

```sh
#!/bin/sh
set -e
cd "$1"
if git rev-parse 2> /dev/null ; then
    echo -n " $(git rev-parse --abbrev-ref HEAD) "
    git log --format=%cr -n2 --reverse . | head -n1 | sed -ne 's/\(.*\) \(w\|m\|y\)\(eeks\|onths\|ears\) ago/ 👻\1\2👻 /p'
fi
```

This normally just prints the current branch, but if the current
directory hasn't been updated recently it'll also give the date of the
second-newest commit.  If that the code hasn't been touched in a long
time that could mean it Just Works&trade; but often it means it's been
abandoned and I'm looking in the wrong place.

Then there's the state that git is in:

```conf
set -g @git_state "#[bg=red fg=white]#(~/.config/scripts/gitstate.sh #{pane_current_path})#[default]"
```

This is normally zero-width, so we don't have to deal with a bright red
patch on the display.  If I see red here then I have to wake up.

I use this to print a string representing what state git is currently
in, if it's in the middle of a merge or rebase or whatever.  If it's not
an empty string I should probably not try to do anything else.

The script is:

```sh
#!/bin/sh
set -e
gitdir=$(git -C "$1" rev-parse --git-dir)
[ -z "$gitdir" ] && exit
r=""
if [ -f "$gitdir/rebase-merge/interactive" ]; then
    r="REBASE-i"
elif [ -d "$gitdir/rebase-merge" ]; then
    r="REBASE-m $(cat $gitdir/rebase-merge/head-name)"
elif [ -d "$gitdir/rebase-apply" ]; then
    if [ -f "$gitdir/rebase-apply/rebasing" ]; then
        r="|REBASE"
    elif [ -f "$gitdir/rebase-apply/applying" ]; then
        r="|AM"
    else
        r="|AM/REBASE"
    fi
fi
echo "$r"
```

### Detecting an idle shell

If a pane was running a command but has gone back to the shell (ie., is
now idle), that's occasionally worth knowing:

```conf
set -g @term_idle "#{==:#{pane_current_command},zsh}"
```

This checks to see if tmux sees the current task as `zsh`.  If it is
then that means it's [probably] just waiting for command input.
Otherwise something is [probably] running.

This will expand to 0 or 1, to be used in other conditionals.  Like so:

```conf
[...] #[#{?#{E:@term_idle},italics,}] [...]
```

This patch, used inside `@tab_title`, returns switches the font to italic if the
terminal appears to be idle, making it slightly easier to see when a comand has
completed.

### Window status and index

There's a window-flags string showing a few things, like `!` for an
alarm state.  Apparently I saw need to pad this to one character to
stabilise the tab size, suggesting that at some point it was dynamic in
length.  This doesn't seem to be necessary anymore, but there it is.
Is it ever longer?  I've never noticed that.

Then the window index #I, then a separator character.  I went with the
lightest [box-drawing character][] I could find which reaches the full
height of the space.

```conf
set -g @tab_state "#[bg=#{@status_tint} fg=white] #{p1:window_flags}#I#[default]"
```

### box-drawing characters for visual separation

I'm not generally into console bling, but I found that having all the
separators be rectangular character cell edges made things harder to
read than if I used [different shapes][box-drawing characters].  Even if
the results aren't all that pretty I still find it easier to read.

What I've done here is put some triangles on the edges of the tabs
matching the background colour of the tab, to turn them from rectangles
into hexagons (or pills in the commented-out versions which need powerline
installed):

```conf
#set -g @tab_left "#[default fg=#{@status_tint} reverse]#[default]"
#set -g @tab_right "#[default fg=#{@status_tint} reverse fill=#{@status_tint}]"
set -g @tab_left "#[default fg=#{@status_tint} reverse]🭮#[default]"
set -g @tab_right "#[default fg=#{@status_tint} reverse fill=#{@status_tint}]🭬"
```

### Cropping tab title to a maximum length on the proper side

I don't want long window titles to produce oversized tabs, so I truncate
them:

```conf
set -g @tab_title "#[#{?#{E:@term_idle},italics,}]#{=/#{?#{E:@term_idle},-,}#{@tab_length}/…:pane_title}"
```

When zsh is waiting for more input it sets the window title to the
current working directory.  I don't want that to be `/home/...` for
every window, so it's better to truncate from the left.

When a command is running, that becomes the window title, and the
essential information there is probably the first word (the command), so
I want to truncate from the right.  One hopes truncation doesn't go so
far as to create dozens of tabs named simply `vim ...`.

The difference in tmux format specifiers is expressed as whether or not
the crop length has a negative prefix on it, as shown above.

### Stitching it all together

Those user settings are then stitched together into the actual
configuration settings:

```conf
set -g status-left-length 50
set -g status-left " #S#{E:@git_summary}#{E:@git_state}#[default fg=#{@status_tint} reverse]🭐"
set -g status-right "#[fg=#{@status_tint} reverse] 🭅#[default]#{s|/dev/||:pane_tty} "

set -g status-style "bg=#77aa66 fg=black"
set -g window-status-style "#{E:status-style}"
set -g window-status-current-style "bg=#66aaff fg=black"

set -g window-status-format "#{E:@tab_state}#{E:@tab_left}#{E:@tab_title}#{E:@tab_right}"
set -g window-status-current-format "#{E:window-status-format}"
set -g window-status-separator ""
```

### A mouse-clickable session selector

```conf
bind -n MouseDown1StatusLeft choose-tree -s
```

This makes it so that I can click that session name in status-left,
and get a list of sessions to choose from:

### Create new windows in current working directory

It generally works better for me to have new shells start out in the
working directory of the shell I'm looking at:

```conf
bind '"' split-window -c "#{pane_current_path}"
bind % split-window -h -c "#{pane_current_path}"
bind c new-window -c "#{pane_current_path}"
```

### Better mouse-based clipboard management

Mouse clipboard handling in tmux is maddening.  If you're in copy mode and you
use the mouse to select something it drops out, and you lose your place, or if
you fix that then you get stuck in copy mode after trying to copy from the pane.

Correct behaviour needs more code.  A lot more code.

```conf
source-file mouse.conf
```

Here's `mouse.conf`:

```conf
set -g set-clipboard on

# True when a root-table mouse event is not ours to turn into a
# selection: the pane is in some mode, or the application in it
# asked for mouse reporting (mouse_any_flag). The handler then
# forwards the event with send -M instead.
%hidden SEL_FORWARD="#{||:#{pane_in_mode},#{mouse_any_flag}}"
%hidden SEL_LEAVE="#{!=:#{@sel_origin},1}"
%hidden SEL_CLEAR="set -p @sel_origin '' ; set -p @sel_mode '' ; set -p @sel_released ''"

# ------------------------------------------------------------------
# Shared endings
# ------------------------------------------------------------------

# Release after a drag: copy, leave copy mode unless the gesture
# started there, clear state.
set -s command-alias[100] 'sel-finish=
    send -X copy-selection
    if -Ft= "$SEL_LEAVE" { send -X cancel }
    run -C "$SEL_CLEAR"
'

set -s command-alias[101] 'sel-enter=
    run -C "$SEL_CLEAR"
    send -X copy-selection-and-cancel
'

# ------------------------------------------------------------------
# Plain click: clear any stale gesture state, otherwise default.
# ------------------------------------------------------------------

set -s command-alias[102] 'sel-down-root=
    selectp -t=
    run -C "$SEL_CLEAR"
    send -M
'

set -s command-alias[103] 'sel-down-copy=
    selectp -t=
    run -C "$SEL_CLEAR"
'

# ------------------------------------------------------------------
# Plain drag.
# Root table: if the pane is already in a mode, or the application
# wants mouse events, forward the event. Otherwise this gesture
# starts outside copy mode, so record that and enter it.
# Copy tables: a drag with no gesture in progress started in
# scrollback, so record that and begin a character selection.
# A drag with a gesture in progress needs nothing here; tmux
# extends the existing selection itself.
# ------------------------------------------------------------------

set -s command-alias[104] 'sel-drag-root=
    if -Ft= "$SEL_FORWARD" { send -M } {
        set -pt= @sel_origin 0
        set -pt= @sel_mode char
        copy-mode -MH
    }
'

set -s command-alias[105] 'sel-drag-copy=
    selectp -t=
    if -F "#{==:#{@sel_mode},}" {
        set -p @sel_origin 1
        set -p @sel_mode char
        send -X begin-selection
    } {
        set -p @sel_released ""
    }
'

# ------------------------------------------------------------------
# Double-click. SecondClick fires on the second press, before any
# drag, which is what makes word-granular dragging possible.
# ------------------------------------------------------------------

set -s command-alias[106] 'sel-second-root=
    selectp -t=
    if -F "$SEL_FORWARD" { send -M } {
        set -p @sel_origin 0
        set -p @sel_mode word
        set -p @sel_released ""
        copy-mode -H
        send -X select-word
        send -X begin-selection
    }
'

set -s command-alias[107] 'sel-second-copy=
    selectp -t=
    set -p @sel_origin 1
    set -p @sel_mode word
    set -p @sel_released ""
    send -X select-word
    send -X begin-selection
'

# ------------------------------------------------------------------
# Triple-click. In the copy tables the origin is only set if this
# gesture has not already recorded one, because a triple-click
# that began as a double-click outside copy mode must still leave
# on release.
# ------------------------------------------------------------------

set -s command-alias[108] 'sel-triple-root=
    selectp -t=
    if -F "$SEL_FORWARD" { send -M } {
        set -p @sel_origin 0
        set -p @sel_mode line
        set -p @sel_released ""
        copy-mode -H
        send -X select-line
        send -X begin-selection
    }
'

set -s command-alias[109] 'sel-triple-copy=
    selectp -t=
    if -F "#{==:#{@sel_origin},}" {
        set -p @sel_origin 1
    }
    set -p @sel_mode line
    set -p @sel_released ""
    send -X select-line
    send -X begin-selection
'

# ------------------------------------------------------------------
# DoubleClick timer. In copy mode, rendezvous with MouseUp:
# copy if already released, otherwise mark @sel_released=timer
# so the eventual release copies.
# ------------------------------------------------------------------

set -s command-alias[110] 'sel-double-root=
    if -Ft= "$SEL_FORWARD" { send -M }
'

set -s command-alias[111] 'sel-double-copy=
    if -Ft= "#{==:#{@sel_released},1}" {
        send -X copy-selection
        if -Ft= "$SEL_LEAVE" { send -X cancel }
        run -C "$SEL_CLEAR"
    } {
        if -Ft= "#{==:#{@sel_mode},word}" {
            set -pt= @sel_released timer
        }
    }
'

# ------------------------------------------------------------------
# Release without dragging.
# Root table: a gesture state here is stale, clear it; otherwise
# forward the release to a mouse-aware application.
# Copy tables: a word selection is marked released for the timer
# handler above; a line selection copies immediately, since no
# further click can upgrade it.
# ------------------------------------------------------------------

set -s command-alias[112] 'sel-up-root=
    if -Ft= "#{@sel_mode}" {
        run -C "$SEL_CLEAR"
    } {
        if -Ft= "#{mouse_any_flag}" { send -M }
    }
'

set -s command-alias[113] 'sel-up-copy=
    if -Ft= "#{==:#{@sel_mode},word}" {
        if -Ft= "#{==:#{@sel_released},timer}" {
            send -X copy-selection
            if -Ft= "$SEL_LEAVE" { send -X cancel }
            run -C "$SEL_CLEAR"
        } {
            set -pt= @sel_released 1
        }
    } {
        if -Ft= "#{==:#{@sel_mode},line}" {
            send -X copy-selection
            if -Ft= "$SEL_LEAVE" { send -X cancel }
            run -C "$SEL_CLEAR"
        }
    }
'

set-hook -g pane-mode-changed[100] 'if -F "#{==:#{pane_in_mode},0}" { run -C "$SEL_CLEAR" }'

# ------------------------------------------------------------------
# Bindings: one per handler, nothing composed here.
# The vi and emacs copy tables share handlers.
# ------------------------------------------------------------------

bind -n MouseDown1Pane sel-down-root
bind -T copy-mode-vi MouseDown1Pane sel-down-copy
bind -T copy-mode MouseDown1Pane sel-down-copy

bind -n MouseDrag1Pane sel-drag-root
bind -T copy-mode-vi MouseDrag1Pane sel-drag-copy
bind -T copy-mode MouseDrag1Pane sel-drag-copy

bind -n SecondClick1Pane sel-second-root
bind -T copy-mode-vi SecondClick1Pane sel-second-copy
bind -T copy-mode SecondClick1Pane sel-second-copy

bind -n TripleClick1Pane sel-triple-root
bind -T copy-mode-vi TripleClick1Pane sel-triple-copy
bind -T copy-mode TripleClick1Pane sel-triple-copy

bind -n DoubleClick1Pane sel-double-root
bind -T copy-mode-vi DoubleClick1Pane sel-double-copy
bind -T copy-mode DoubleClick1Pane sel-double-copy

bind -n MouseUp1Pane sel-up-root
bind -T copy-mode-vi MouseUp1Pane sel-up-copy
bind -T copy-mode MouseUp1Pane sel-up-copy

bind -T copy-mode-vi MouseDragEnd1Pane sel-finish
bind -T copy-mode MouseDragEnd1Pane sel-finish

bind -T copy-mode-vi Enter sel-enter
bind -T copy-mode Enter sel-enter
```

## A couple of other notes

While messing about with the configuration file, you can reload it with:

```sh
tmux source-file ~/.config/tmux/tmux.conf
```

In place of tools like `xsel` or `pbcopy`/`pbpaste`, the tmux-equivalent tools
for piping into and out of the clipboard are:

```sh
... | tmux loadb -
tmux saveb - | ...
```


Other references:
* [tmux format strings][]
* [box-drawing characters][]
* [Nerd Font cheat sheet][]

[tmux]: <https://github.com/tmux/tmux/wiki>
[zsh]: <https://www.zsh.org/>
[tmux format strings]: <https://github.com/tmux/tmux/wiki/Formats>
[box-drawing characters]: <https://en.wikipedia.org/wiki/Box-drawing_characters>
[Nerd Font cheat sheet]: <https://www.nerdfonts.com/cheat-sheet>
