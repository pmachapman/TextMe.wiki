## TextMe Won't Update

This is a bug present in 1.3.4. Update to the latest version by downloading the latest version from this website.

## TextMe Randomly Asks Me To Save The Open Note

This was an unintended side effect of the “Database Can Be Modified Outside of TextMe And TextMe Automatically Updates The Database List” bug. It is fixed in version 1.3.4. Update using the Update button in TextMe.

## TextMe Won't Refresh The Note List

Update to the latest version by downloading the latest version from this website.

## TextMe Won't Run

You need to run at least Windows 95 or NT 4.0 and must have the Visual Basic 6 Runtime Files installed to run TextMe.

To use the Web Update, you must have Internet Explorer installed.

If TextMe still fails to start, please see the section  "Causes Of The Cannot Start TextMe Error Message."

## I Can't Right Click In A Note

Select the text, then right click in a blank space near the bottom-right of the selected text. A menu should popup with options such as Undo and Copy and Paste.

## Causes Of The Cannot Start TextMe Error Message

The "TextMe Cannot Start" error message can be caused by several problems.

 1. **Textfiles Folder Does Not Exist**

    If the Textfiles folder does not exist, TextMe will not start. To fix this problem, create a folder called Textfiles in your TextMe folder, or extract the contents of the TextMe Zip File again to the same or a different folder. This is automatically done in version 1.5.

 2. **Registry Access Not Enabled On A Corporate Network**

    This only happens very rarely on some corporate networks. Please contact your System Administrator to enable Registry access or permissions for TextMe.

 3. **TextMe Registry Keys Are Invalid**

    This problem only happens when the TextMe registry settings are modified by a Registry Editing Program or a Beta Version of TextMe. To fix this,

     1. Download the Registry Patch.
     2. Extract the contents of the zip file to a folder.
     3. Open the TextMe.reg file by double-clicking on it.
     4. When it asks "Are you sure you want to add the information in (file) to the registry?", click Yes.
     5. When it reports that the data was successfully entered, click Ok. If the data was not successfully entered, please contact your System Administrator.
     6. Run TextMe.

     An automatic version of this patch is included in version 1.5 of TextMe.

## Removing Salamander

Run the uninstall program supplied with the Salamander Zip File (Uninstall.exe) to uninstall Salamander.

If that fails, follow these instructions to remove Salamander:

 1. In the Start Menu, select Run then type:

    `regsvr32 salamander.dll /u`
 2. A message should appear saying:

    `DllUnregisterServer in salamander.dll succeeded.`

 3. Using Windows Explorer or My computer, navigate to your System Folder.

    Here is a list of the usual locations of the System Folder
      * Windows 7 Or Higher (64-Bit) - C:\Windows\SysWow64
      * Windows XP Or Higher - C:\Windows\System32
      * Windows NT/2000 - C:\Winnt\System32
      * Windows 95/98/Me - C:\Windows\System

 4. Delete the file Salamander.dll

## Adding Valid Notes That TextMe Reports Are Invalid

This commonly happens on disks that are swapped between Windows and Mac OS.

To fix this, open the file in Notepad, delete the last two characters in the document. This includes any blank lines or spaces at the end of the file. Retype the characters if they are necessary.

Save the file and add it to the TextMe database.

This bug is caused by the way the file was created or modified, TextMe's method for opening text files and TextMe's safeguards against database corruption. This behaviour cannot be fixed in TextMe.

If a file can be opened in Notepad, it does not necessarily mean it is a valid note. Some examples of files like this are certain .reg files which contain Windows and driver related settings.

The only other way to add files which TextMe believes are corrupted is by opening them in Notepad, then dragging the text of the file into TextMe.

## A TextMe Note Dragged To The Desktop Cannot Be Opened

This happens because Windows does not recognise the file extension of the note.
This is because TextMe does not use the file extension system, unless you specify it in the name of the note.

To allow a note to be recognised by Windows before you drag it to the desktop:

 1. Select the note you want to drag to the desktop
 2. Press the rename button in TextMe's toolbar
 3. Add ".txt" (without the quotation marks) to the end of the name of the note
 4. Press Ok
 5. Drag the note to the desktop

Windows will now recognise the note as a text file.

This bug also applies to opening notes in TextMe's TextFiles folder from Windows Explorer and My Computer.

A fix for this bug will be included in TextMe version 2.0.

For more information, refer to Handy Tip #1 in the note Welcome To TextMe, present in the note database of all new installations of TextMe.