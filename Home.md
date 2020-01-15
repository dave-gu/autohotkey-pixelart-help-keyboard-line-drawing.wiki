"Welcome to the autohotkey-pixelart-help-keyboard-line-drawing wiki!"\
Since the autohotkey binaries are small, I have included them in this repository.  Let's examine the drawception.ahk to realize the usage.\
\
Look at lines 2 through 7.  i:: sets up the hotkey here to be active whenever the i key is pressed.  The while GetKeyState loop allows the action within to be repeated while the key is held.  Inside of the loop is line 5, MouseMove, 0, -1,, R.  The MouseMove "function" of AutoHotkey is being used in the relative coordinate mode, and with the first axis being horizontal, positive towards the right, and the second axis being vertical, positive towards the bottom of the screen.  Thus, when the "i" key is held, the mouse cursor continuously moves downwards by one pixel.\
\
Anyways, check line 130.  Pause::Suspend.  The Pause / Break key (above pgup) will suspend and alternately unsuspend the hotkeys of the script so that you can type normally or continue using the script.\
\
The Spacebar is used to click down.  In almost all cases this will be the input necessary to draw in a raster editor like mspaint, Photoshop, or others.\
\
The other letters that move the mouse cursor are: i, j, k, l, m, u, o, ., p, [, ', and also wasd, zqec, rtfg, which do not repeat the movement continuously.\
\
In order to run the script, I will include a bat file, but otherwise, drag the .ahk file onto the autohotkey executable.  The bat script runs it with the Ansi 32 bit version.  You can stop the script by right clicking the green icon in the notification area and exiting from that context menu.