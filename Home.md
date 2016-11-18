# Program Overview:
The program is a lightweight notepad application for Windows 7 created using Qt application framework over C++ code. Its purpose is to demonstrate knowledge of the Qt application framework and C++. The repository contains a deployed copy of the code in the release folder. Credits belong to Steven Karr for all coding and to various authors for icon artwork, see readme.

## Demonstration of Features:

**New Document**

![](https://github.com/stevenkarr/Qt-Notepad/blob/master/Demo%20Pictures/1.png)


**Basic Saving**

![](https://github.com/stevenkarr/Qt-Notepad/blob/master/Demo%20Pictures/2.png)


**Print Document**

![](https://github.com/stevenkarr/Qt-Notepad/blob/master/Demo%20Pictures/3.png)


**Find and Replace**

![](https://github.com/stevenkarr/Qt-Notepad/blob/master/Demo%20Pictures/4.png)


**Edit Menu Features**

![](https://github.com/stevenkarr/Qt-Notepad/blob/master/Demo%20Pictures/5.png)


**Unsaved Changes Confirmation**

![](https://github.com/stevenkarr/Qt-Notepad/blob/master/Demo%20Pictures/6.png)


**Detailed explanation of features:**

* New, Open, Save, and Save As will notify the user if they are about to lose unsaved changes in a confirmation dialog
* The status of whether the document has unsaved changes or not is displayed with an asterisk appended to the file name in the application window's title
* Any dialog will default to the user's home location, but will remember the last accessed location and return there should they open another dialog. For example, the first time tries to save a new document, the save window will default to the user's home directory. Should they save it in "My Documents", the next time they save another document without closing the application the save as window will default to "My Documents".

* Font
    * The user may open a standard font dialog window which will affect the selected text

* Cut, Copy, & Paste
    * The user may cut, copy, and paste the selected text anywhere in the document

* Undo & redo
    * The user may undo and redo operations performed on the document

* Insert Date
    * Inserts as plaintext the current date in the following format: Month DD, YYYY

* About
    * Displays information regarding the application