## TOC

* How to preserve the order of copied items on copy or pasting multiple items    
* Pasting single/multiple items

## Questions and answers

### How to preserve the order of copied items on copy or pasting multiple items [#165](https://github.com/hluk/CopyQ/issues/165#issuecomment-34745058)
1. reverse order of selected items with `Ctrl+Shift+R` and copy them or
1. select items in reverse order and copy

### Pasting single/multiple items [#165](https://github.com/hluk/CopyQ/issues/165#issuecomment-34957089)
`Return` key copies the whole item (with all formats) to the clipboard and -- if the "Paste to current window" option is enabled -- it sends `Shift+Insert` to previous window. So the target application decides what format to paste on `Shift+Insert`.

If you select more items and press `Return`, just the concatenated text of selected items is put into clipboard. Thought it could do more in future, like join HTML, images or other formats.