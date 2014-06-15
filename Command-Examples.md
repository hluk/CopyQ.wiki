Here are some useful commands for CopyQ (version 2.2.0 or greater required).

If you want to use any of the commands below, copy it to clipboard and paste it to CopyQ preferences to the command list under _Commands_ tab.

### Linkify

Creates interactive link from plain text.

```
[Command]
Name=Linkify
Match=^(https?|ftps?|file|mailto)://
Command="copyq:\nvar link = str(arguments[1]);\nvar href = '<a href=\"###\">###</a>';\nwrite(\n  'text/plain', link,\n  'text/html', href.replace(/###/g, link)\n);"
Separator=\\n
Input=text/plain
Automatic=true
Remove=true
Icon=\xf127
```

### Highlight Text

Highlight all occurrences of a text (change `x = "text"` to match something else than `text`).

```
[Command]
Name=Highlight Text
Command="copyq:\nx = \"text\"\nstyle = \"background: yellow; text-decoration: underline\"\n\ntext = str(arguments[1])\nx = x.toLowerCase()\nlowertext = text.toLowerCase()\nhtml = \"\"\na = 0\nesc = function(a, b) {\n    return escapeHTML( text.substr(a, b - a) )\n}\n\nwhile (1) {\n    b = lowertext.indexOf(x, a)\n    if (b != -1) {\n        html += esc(a, b) + \"<span>\" + esc(b, b + x.length) + \"</span>\"\n    } else {\n        html += esc(a, text.length)\n        break\n    }\n    a = b + x.length;\n}\n\ntab( selectedtab() )\nwrite(\n    index(),\n    \"text/plain\", text,\n    \"text/html\",\n        \"<html><head><style>span{\"\n        + style +\n        \"}</style></head><body>\"\n        + html +\n        \"</body></html>\"\n)"
Separator=\\n
Input=text/plain
Wait=true
InMenu=true
```

### Render HTML

Render HTML code.

```
[Command]
Name=Render HTML
Match=^\\s*<(!|html)
Command="copyq:\ntab(selectedtab())\nhtml = arguments[1]\nwrite(index() + 1, \"text/html\", html)"
Separator=\\n
Input=text/plain
InMenu=true
```

### Translate to English

Pass to text to [Google Translate](https://translate.google.com/).

```
[Command]
Name=Translate to English
Command="copyq:\ntext = str(arguments[1])\nurl = \"https://translate.google.com/#auto/en/???\"\n\nx = url.replace(\"???\", encodeURIComponent(text))\nhtml = '<html><head><meta http-equiv=\"refresh\" content=\"0;url=' + x + '\" /></head></html>'\n\ntab(selectedtab())\nwrite(index() + 1, \"text/html\", html)"
Separator=\\n
Input=text/plain
InMenu=true
```

### Paste and Forget

Paste selected items and clear clipboard.

```
[Command]
Name=Paste and Forget
Command="copyq:\ntab(selectedtab())\nitems = selecteditems().split('\\n').slice(1)\nif (items.length > 1) {\n    text = \"\"\n    for (i in items)\n        text += read(i);\n    copy(text)\n} else {\n    select(items[0])\n}\n\nhide()\npaste()\ncopy(\"\")"
InMenu=true
Icon=\xf0ea
Shortcut=Ctrl+Return
```

### Render Math Equations

Render math equations using [MathJax](http://www.mathjax.org/) (e.g. `$$x = {-b \pm \sqrt{b^2-4ac} \over 2a}$$`).

```
[Command]
Name=Render Math Equations
Command="copyq:\ntext = str(arguments[1])\njs = \"http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML\"\n\nhtml = '<html><head><script type=\"text/javascript\" src=\"' + js + '\"></script></head><body>' + escapeHTML(text) + '</body></html>';\n\ntab(selectedtab())\nwrite(index() + 1, \"text/html\", html)"
Separator=\\n
InMenu=true
Icon=\xf12b
```

### Move Images to Other Tab

With this command active, images won't be saved in the first tab. This can make application a bit more snappier since big image data won't need to be loaded when main window is displayed or clipboard is stored for the first time.

```
[Command]
Name=Move Images to Other Tab
Input=image/png
Automatic=true
Remove=true
Icon=\xf03e
Tab=&Images
```

### Copy Clipboard to Window Tabs

Following command automatically adds new clipboard to tab with same name as title of the window where copy operation was performed.

```
[Command]
Name=Window Tabs
Command="copyq:
    item = unpack(input())
    window_title = item[\"application/x-copyq-owner-window-title\"]
    if (window_title) {
        // Remove the part of window title before dash
        // (it's usually document name or URL).
        tabname = str(window_title).replace(/.* (-|\x2013) /, \"\")
        tab(\"Windows/\" + tabname)
        write(\"application/x-copyq-item\", input())
    }
    "
Input=application/x-copyq-item
Automatic=true
Icon=\xf009
```

### Quickly Show Current Clipboard Content

Quickly pop up notification with text in clipboard using `Win+Alt+C` system shortcut.

```
[Command]
Name=Show clipboard
Command="copyq:\nseconds = 2;\npopup(\"\", clipboard(), seconds * 1000)"
GlobalShortcut=Meta+Alt+C
```