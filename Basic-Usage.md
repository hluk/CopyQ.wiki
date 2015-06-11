Basic Usage
===========

This page describes some of the basic functionality of CopyQ clipboard manager.

Starting the Application
------------------------

Start the CopyQ with command `copyq` or just double-click the program icon.

This starts clipboard monitor, command interface and graphical interface accessible from tray. By default the application *stores any new clipboard content in list in the first tab*. This can be temporarily disabled from *File* and tray menus or permanently disabled from configuration.

Main window can be opened by either left clicking on tray icon, running command `copyq show` or using shortcut which can be added from Command Dialog [F6].

Basic Clipboard Manipulation
----------------------------

Try to copy some text to clipboard.

The copied text should be immediately accessible as first item in the list in main window. You can *edit* the item by selecting it and pressing **F2** key. After editing *save* the item with **F2** key.

Create *new item* with **Ctrl+N** and type "test" and press **F2**. This creates new item at the top of the list and changes text in clipboard to "test".

Searching
---------

In the list you can *search* for items just by *typing some text*.

For example type "test" to hide items that don't contain "test" text. Pressing **enter** moves the selected item to top of list (and to the clipboard).

Tray
----

To quickly copy item to clipboard you can select the item in tray menu. To display the menu either right-click on tray icon, run command `copyq menu` or use a custom system-wide shortcut.

After selecting an item in tray menu and pressing enter (pressing a number key works as well) the item is copied to the clipboard.

Command Line
------------

Tabs, items, clipboard and configuration can be changed through command line interface. Run command `copyq help` to see complete list of commands and their description.

To add new item to tab with name "notes" run:

    copyq tab notes add "This is the first note."

To print the item:

    copyq tab notes read 0

Add other item:

    copyq tab notes add "This is second note."

and print all items in the tab:

    copyq eval -- "tab('notes'); for(i=size(); i>0; --i) print(str(read(i-1)) + '\n');"

This will print:

    This is the first note.
    This is second note.

More Advanced Usage
-------------------

Among other things that are possible with CopyQ are:
 * open video player if text copied in clipboard is URL with multimedia,
 * store text copied from a code editor in "code" tab,
 * store URLs in different tab,
 * save screenshots (print-screen),
 * load all files from directory to items (create image gallery),
 * replace a text in all matching items,
 * run item as a Python script.
