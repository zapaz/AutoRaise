**AutoRaise**

**This fork reads no keyboard input**

This is a privacy-hardened fork of [sbmpost/AutoRaise](https://github.com/sbmpost/AutoRaise) by sbmpost (GPL-3.0). Hover-to-focus and hover-to-raise still work from mouse-position polling. Every keyboard event tap and every read of keyboard or modifier state has been removed. Config and command-line flags cannot turn that back on.

Dropped:

- Command-Tab and Command-` (backtick) detection. Upstream used a listen-only `CGEventTap` on key-down and modifier-flag changes so the pointer could warp to the window you switched to. That warp no longer runs.
- `disableKey` and `invertDisableKey` (hold Control or Option to pause). If a config file or command line still passes them, they are ignored and a message is printed. The previous default, holding Control to pause, is gone.
- Modifier polling via `CGEventCreateKeyboardEvent` and `CGEventGetFlags`.

Behaviour that changes as a result:

- **No pause after Command-Tab.** Upstream skipped three polls (150 ms by default) after you released Command. Without that pause, moving the mouse right after a switch can raise the window under the pointer and undo the switch.
- **`invertDisableKey=true` no longer limits AutoRaise to when a key is held.** It used to act only while you held the modifier. It now acts all the time, and the notice is only printed to the terminal, so you will not see it when running AutoRaise.app.
- **`-altTaskSwitcher true` does not warp on every Command-Tab.** Upstream always warped after Command-Tab, unless the pointer was over the Dock or menu bar. This build cannot tell Command-Tab from any other activation, so it also skips the warp when the mouse is moving or is already over a window of the activated application.

Cursor warp when an application becomes active is still available with `-altTaskSwitcher`. That path follows application-activation notifications and the mouse position. It does not read the keyboard.

When you hover a window it will be raised to the front (with a delay of your choosing) and gets the focus.
See also [on stackoverflow](https://stackoverflow.com/questions/98310/focus-follows-mouse-plus-auto-raise-on-mac-os-x)

AutoRaise works on windows. Panes drawn inside a single window, such as tmux or iTerm splits, are not windows as far as
macOS is concerned and cannot be focused separately.

**Two repositories**

The repository you are currently looking at holds AutoRaise itself: the part that does the raising and focusing with all the command
line options. The menu bar app with its preferences window is a separate upstream project, [AutoRaise-UI](https://github.com/sbmpost/AutoRaise-UI).
So things that are about the interface go there and anything about the raising and focusing belongs here.
The upstream menu bar app bundles the upstream AutoRaise, which does read the keyboard. This fork does not provide a menu bar app.

**Quick start**

1. Download the [latest release of this fork](https://github.com/zapaz/AutoRaise/releases/latest). It holds the command line version, for Apple Silicon only.
   On an Intel Mac, or to get AutoRaise.app, compile it yourself (see below).
2. In Finder, double click the downloaded file to unpack.
3. Start AutoRaise from a terminal, in the unpacked folder: `./AutoRaise`
4. Give permissions when asked, in System Settings/Accessibility, then start AutoRaise again.

The binary is not notarized by Apple. If macOS refuses to open it, allow it in System Settings/Privacy & Security, or compile it yourself.

*Important*: Do not use the [upstream releases](https://github.com/sbmpost/AutoRaise/releases) if you want a version that does not read the keyboard.

*Important*: When you enable Accessibility in System Settings, if you see an older AutoRaise item in the
Accessibility pane, first remove it **completely** (clicking the minus). Then start AutoRaise again.
The item should re-appear so that you can properly enable Accessibility.

**Compiling AutoRaise**

To compile AutoRaise yourself, download the master branch from [here](https://github.com/zapaz/AutoRaise/archive/refs/heads/master.zip)
and use the following commands:

    unzip -d ~ ~/Downloads/AutoRaise-master.zip
    cd ~/AutoRaise-master && make clean && make && make install

**Advanced compilation options**

  * ALTERNATIVE_TASK_SWITCHER: Defaults `-altTaskSwitcher` to true, so the pointer warps when an application is activated. Command-Tab detection has been removed, because it required a keyboard event tap. With this flag, some activations can still warp the pointer unexpectedly.

  * OLD_ACTIVATION_METHOD: Enable this flag if one of your applications is not raising properly. This can happen if the
  application uses a non native graphic technology like GTK or SDL. It could also be a [wine](https://www.winehq.org) application.
  Note this will introduce a deprecation warning.

  * EXPERIMENTAL_FOCUS_FIRST: Enabling this flag adds support for first focusing the hovered window before actually raising it.
  Or not raising at all if the -delay setting equals 0. This is an experimental feature. It relies on undocumented private API
  calls. *As such there is absolutely no guarantee it will be supported in future OSX versions*.

Example advanced compilation command:

    make CXXFLAGS="-DOLD_ACTIVATION_METHOD -DEXPERIMENTAL_FOCUS_FIRST" && make install

**Running AutoRaise**

After making the project, you end up with these two files:

    AutoRaise (command line version)
    AutoRaise.app (version without GUI)

The first binary is to be used directly from the command line and accepts parameters. The second binary, AutoRaise.app, can
be used without a terminal window and relies on the presence of a configuration file. AutoRaise.app runs on the background and
can only be stopped via "Activity Monitor" or the AppleScript provided near the bottom of this README.

**Command line usage:**

    ./AutoRaise -pollMillis 50 -delay 1 -warpX 0.5 -warpY 0.1 -scale 2.5 -warpOnlyAcrossScreens false -altTaskSwitcher true -requireMouseStop false -requireMultipleScreens false -requireScreenChange false -ignoreSpaceChanged false -ignoreApps "App1,App2" -ignoreTitles "^window$" -stayFocusedBundleIds "Id1,Id2" -mouseDelta 0.1

*Note*: focusDelay is only supported when compiled with the "EXPERIMENTAL_FOCUS_FIRST" flag.

  - pollMillis: How often to poll the mouse position and consider a raise/focus. Lower values increase responsiveness but also CPU load. Minimum = 20 and default = 50.

  - delay: Raise delay, specified in units of pollMillis. Disabled if 0. A delay > 1 requires the mouse to stop for a moment before raising.

  - focusDelay: Focus delay, specified in units of pollMillis. Disabled if 0. A delay > 1 requires the mouse to stop for a moment before focusing.

  - warpX: A Factor between 0 and 1. Makes the mouse jump horizontally to the activated window. By default disabled.

  - warpY: A Factor between 0 and 1. Makes the mouse jump vertically to the activated window. By default disabled.

  - scale: Enlarge the mouse for a short period of time after warping it. The default is 2.0. To disable set it to 1.0.

  - warpOnlyAcrossScreens: Only warp the mouse if the activated window is on a different screen than the mouse.
    The default is false.

  - altTaskSwitcher: Set to true to warp the pointer when an application is activated. This follows activation notifications and does not read the keyboard. Command-Tab and Command-` detection has been removed, so leaving this false disables warping. The warp is skipped when the mouse is moving or is already over a window of the activated application.

  - requireMouseStop: Require the mouse to stop moving before raise/focus. The default is true.

  - requireMultipleScreens: Only raise/focus while two or more screens are connected. The default is false.

  - requireScreenChange: Only raise/focus when the window under the mouse is on a different screen than the window
    that currently has focus. The default is false.

  - ignoreSpaceChanged: Do not immediately raise/focus after a space change. The default is false.

  - invertDisableKey: Ignored. This build does not read the keyboard. AutoRaise acts all the time, not only while a modifier is held.

  - invertIgnoreApps: Turns the ignoreApps parameter into an includeApps parameter. The default is false.

  - ignoreApps: Comma separated list of apps for which you would like to disable focus/raise.

  - ignoreTitles: Comma separated list of window titles (a title can be an ICU regular expression) for which you would like to disable focus/raise.

  - stayFocusedBundleIds: Comma separated list of app bundle identifiers that shouldn't lose focus even when hovering the mouse over another window.

  - disableKey: Ignored. This build does not read the keyboard. Holding a modifier no longer pauses AutoRaise.

  - mouseDelta: Requires the mouse to move a certain distance. 0.0 = most sensitive whereas higher values decrease sensitivity.

  - verbose: Set to true to make AutoRaise show a log of events when started in a terminal.
    
AutoRaise can read these parameters from a configuration file. To make this happen, create a **~/.AutoRaise** file or a
**~/.config/AutoRaise/config** file. The format is as follows:

    #AutoRaise config file
    pollMillis=50
    delay=1
    focusDelay=0
    warpX=0.5
    warpY=0.1
    scale=2.5
    warpOnlyAcrossScreens=false
    altTaskSwitcher=true
    requireMouseStop=true
    requireMultipleScreens=false
    requireScreenChange=false
    ignoreSpaceChanged=false
    invertIgnoreApps=false
    ignoreApps="IntelliJ IDEA,WebStorm"
    ignoreTitles="\\s\\| Microsoft Teams,^window$,..."
    stayFocusedBundleIds="com.apple.SecurityAgent,..."
    mouseDelta=0.1

**AutoRaise.app usage:**

    a) setup configuration file, see above ^
    b) open /Applications/AutoRaise.app (allow Accessibility if asked for)
    c) either stop AutoRaise via "Activity Monitor" or read on:

To toggle AutoRaise on/off with a keyboard shortcut, paste the AppleScript below into an automator service workflow. Then
bind the created service to a keyboard shortcut via System Preferences|Keyboard|Shortcuts. macOS handles that shortcut; AutoRaise does not see the keystroke. This also works for AutoRaise.app
in which case "/Applications/AutoRaise" should be replaced with "/Applications/AutoRaise.app"

Applescript:

    on run {input, parameters}
        tell application "Finder"
            if exists of application process "AutoRaise" then
                quit application "/Applications/AutoRaise"
                display notification "AutoRaise Stopped"
            else
                launch application "/Applications/AutoRaise"
                display notification "AutoRaise Started"
            end if
        end tell
        return input
    end run

**Troubleshooting & Verbose logging**

If you experience any issues, it is suggested to first check these points:

- Are you using the latest version?
- Does it work with the command line version?
- Are you running other mouse tools that might intervene with AutoRaise?
- Are you running two AutoRaise instances at the same time? Use "Activity Monitor" to check this.
- Is Accessibility properly enabled? To be absolutely sure, remove any previous AutoRaise items
that may be present in the System Preferences|Security & Privacy|Privacy|Accessibility pane. Then
start AutoRaise and enable accessibility again.

If after checking the above you still experience the problem, I encourage you to create an issue
in github. It will be helpful to provide (a small part of) the verbose log, which can be enabled
like so:

    ./AutoRaise <parameters you would like to add> -verbose true

The output should look something like this:

    v5.8 by sbmpost(c) 2026, no keyboard input, usage:

    AutoRaise
      -pollMillis <20, 30, 40, 50, ...>
      -delay <0=no-raise, 1=no-delay, 2=50ms, 3=100ms, ...>
      -focusDelay <0=no-focus, 1=no-delay, 2=50ms, 3=100ms, ...>
      -warpX <0.5> -warpY <0.5> -scale <2.0>
      -warpOnlyAcrossScreens <true|false>
      -altTaskSwitcher <true|false>
      -requireMouseStop <true|false>
      -requireMultipleScreens <true|false>
      -requireScreenChange <true|false>
      -ignoreSpaceChanged <true|false>
      -invertIgnoreApps <true|false>
      -ignoreApps "<App1,App2, ...>"
      -ignoreTitles "<Regex1, Regex2, ...>"
      -stayFocusedBundleIds "<Id1,Id2, ...>"
      -mouseDelta <0.1>
      -verbose <true|false>
      -disableKey (ignored: this build does not read the keyboard)
      -invertDisableKey (ignored: this build does not read the keyboard)

    Started with:
      * pollMillis: 50ms
      * delay: 0ms
      * focusDelay: disabled
      * ignoreSpaceChanged: false
      * invertIgnoreApps: false
      * verbose: true

    Compiled with:
      * OLD_ACTIVATION_METHOD
      * EXPERIMENTAL_FOCUS_FIRST

    2026-02-01 14:25:56.192 AutoRaise[44780:1615626] AXIsProcessTrusted: YES
    2026-02-01 14:25:56.216 AutoRaise[44780:1615626] System cursor scale: 1.000000
    2026-02-01 14:25:56.284 AutoRaise[44780:1615626] Mouse window: AutoRaise — AutoRaise -verbose 1
    2026-02-01 14:25:56.285 AutoRaise[44780:1615626] Focused window: AutoRaise — AutoRaise -verbose 1
    2026-02-01 14:25:56.287 AutoRaise[44780:1615626] Desktop origin (-1920.000000, -360.000000)
    ...
    ...

*Note*: Dimentium created a [homebrew formula](https://github.com/Dimentium/homebrew-autoraise) for the upstream tool. It does not install this fork.
