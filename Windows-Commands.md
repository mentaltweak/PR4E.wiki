cd - display current directory. Short for "change directory".
cd .. - move up the directory tree one level. Doing this from C:\Users\JohnSmith\Desktop will take you to C:\Users\JohnSmith, for example.
cd %userprofile%\Desktop - takes you to the currently logged in users desktop on most versions of Windows
cd C:\Users\JohnSmith\Desktop - takes you to the desktop on Win 7 and 8. Replace JohnSmith with your logon or profile name.
cd C:\Documents and Settings\XXXX\Desktop - takes you to desktop

**cd \** - brings you back to the root of the current drive
**X:** - takes you to the last used location on drive X (typically, use C: or D:). It defaults to the root directory if you have not previously cd'd to anywhere on that drive.
**dir** - Display a list of files and folders, very fast.
**dir /p** - Display´s long lists of files and folders per "pages". Slower.
**dir /?** - Shows commands for folders and subfolders in the current folder/directory.
**cls** - Clear the screen
**del** - Delete

dir > myfile - creates a text file named myfile containing the directory listing. 

To open it with Notepad, just type "Notepad myfile" at the prompt.

exit - Closes the command window [alternative, click on "X" button]
F3 - Repeats previous command