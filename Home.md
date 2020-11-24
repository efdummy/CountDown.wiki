# Count down window
Count down is usefull to control the speech time in a conference where slides, images or videos are displayed.
Just start CountDonw.exe and it will display discreetly on the screen the remaining seconds for your speech.
You can let CountDown.exe in the Background. When the time is over, it will go back in the foreground (one time) and display a red background.
It will also display the number of seconds of the exeeding time.

## Display a small Window with a running count down
* Count down starting value is given by the file name (for example 240.exe for 240 seconds which is 4 minutes)
* Change the exe file name (rename the file) if you need a different starting value
* By default (if the shape of exe filename is not <integer>.exe), the count down will be of 10 seconds
* When the count down is over, the backgroung of the Windows becomes red

## Hints
Build the exe and then copy it multiple times with the following names in the same folder:
60.exe (1 mn) 180.exe (3 mn) 300.exe (5 mn) 600.exe (10 mn) 1800.exe (30 mn) 3600.exe (1 hour) etc.

## Technical details
* C#
* XAML
* MVVM
* Visual Studio 2019