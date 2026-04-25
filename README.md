# Shortcuts-Debug-
Steps to enabling the built in Shortcut Debugger on macOS
# Enable Shortcuts Debug Flags

This runbook enables hidden Shortcuts debug flags, relaunches Shortcuts, and invokes the debug menu action directly.

## Flags

Enable these defaults:

- `WFShowDebugMenu`
- `WFParameterSummaryDebugOverlayKey`
- `WFLeakDetectionEnabled`
- `WFSyncEventLoggingEnabled`

Additional developer-facing defaults found in the local WorkflowKit strings:

- `WFShowAttribution`
- `WFShowInternalAppsInOpenApp`
- `WFShowModeration`
- `WFShowProfileButton`
- `WFShowProfileEditButton`

## Enable

Quit Shortcuts first:

```zsh
osascript -e 'tell application "Shortcuts" to quit'
```

Write the flags into the Shortcuts app-group preferences:

```zsh
PREF="$HOME/Library/Group Containers/group.is.workflow.my.app/Library/Preferences/group.is.workflow.my.app.plist"

defaults write "$PREF" WFShowDebugMenu -bool YES
defaults write "$PREF" WFParameterSummaryDebugOverlayKey -bool YES
defaults write "$PREF" WFLeakDetectionEnabled -bool YES
defaults write "$PREF" WFSyncEventLoggingEnabled -bool YES

defaults write "$PREF" WFShowAttribution -bool YES
defaults write "$PREF" WFShowInternalAppsInOpenApp -bool YES
defaults write "$PREF" WFShowModeration -bool YES
defaults write "$PREF" WFShowProfileButton -bool YES
defaults write "$PREF" WFShowProfileEditButton -bool YES

killall cfprefsd 2>/dev/null || true
```

Verify:

```zsh
for KEY in \
  WFShowDebugMenu \
  WFParameterSummaryDebugOverlayKey \
  WFLeakDetectionEnabled \
  WFSyncEventLoggingEnabled \
  WFShowAttribution \
  WFShowInternalAppsInOpenApp \
  WFShowModeration \
  WFShowProfileButton \
  WFShowProfileEditButton
do
  printf '%s=' "$KEY"
  defaults read "$PREF" "$KEY"
done
```

Each value should print `1`.

## Launch Shortcuts

```zsh
open -a Shortcuts
sleep 2
```

## Launch the Debugger

The app action is:

```objc
[[NSApplication sharedApplication] sendAction:@selector(showDebugMenu:) to:nil from:nil]
```

One practical way to invoke that against the running Shortcuts process is with `lldb`:

```zsh
PID="$(pgrep -x Shortcuts | head -1)"

lldb -p "$PID" \
  -o 'expr -l objc++ -O -- [[NSApplication sharedApplication] sendAction:@selector(showDebugMenu:) to:nil from:nil]' \
  -o detach \
  -o quit
```

If macOS denies the attach, allow the terminal app you are using under System Settings > Privacy & Security > Developer Tools, then rerun the `lldb` command.

## Disable

```zsh
PREF="$HOME/Library/Group Containers/group.is.workflow.my.app/Library/Preferences/group.is.workflow.my.app.plist"

for KEY in \
  WFShowDebugMenu \
  WFParameterSummaryDebugOverlayKey \
  WFLeakDetectionEnabled \
  WFSyncEventLoggingEnabled \
  WFShowAttribution \
  WFShowInternalAppsInOpenApp \
  WFShowModeration \
  WFShowProfileButton \
  WFShowProfileEditButton
do
  defaults delete "$PREF" "$KEY" 2>/dev/null || true
done

killall cfprefsd 2>/dev/null || true
osascript -e 'tell application "Shortcuts" to quit'
open -a Shortcuts
```
