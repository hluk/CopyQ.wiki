# Translations
Most of the translations for the installer are taken directly from the installer generator Inno Setup (http://www.jrsoftware.org/isinfo.php).

You can add translations for CopyQ-specific messages in `shared/copyq.iss`. Just copy lines starting with `en.` from `[Custom Messages]` section and change prefix to `de.` (for german translation).

# Build
To generate `install.exe` you need to open the `copyq.iss` file with Inno Setup. It's quiet easy except you'll need to copy compiled files and needed libraries to `C:\dev\copyq`. This path can be changed in the `copyq.iss` file. All necessary files are listed under `[Files]` section -- you can skip libs for Qt 4 if you use Qt 5.