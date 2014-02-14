# TOC

* [How to preserve the order of copied items on copy or pasting multiple items](#1)
* [How does pasting single/multiple items internally work](#2)
* [How to open the menu or contextmenu with only the keyboard](#3)

# Questions and answers

### <a name="1">How to preserve the order of copied items on copy or pasting multiple items</a>
1. reverse order of selected items with `Ctrl+Shift+R` and copy them or
1. select items in reverse order and copy

see issue [#165](https://github.com/hluk/CopyQ/issues/165#issuecomment-34745058)

### <a name="2">How does pasting single/multiple items internally work</a>
`Return` key copies the whole item (with all formats) to the clipboard and -- if the "Paste to current window" option is enabled -- it sends `Shift+Insert` to previous window. So the target application decides what format to paste on `Shift+Insert`.

If you select more items and press `Return`, just the concatenated text of selected items is put into clipboard. Thought it could do more in future, like join HTML, images or other formats.

see issue [#165](https://github.com/hluk/CopyQ/issues/165#issuecomment-34957089)

### <a name="3">How to open the menu or contextmenu with only the keyboard</a>
1. use `Alt+I` to open the item menu
1. use the `Menu` key on your keyboard to open the contextmenu of an item