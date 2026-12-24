# MyGUIEngine.dll that hands messages to Lua

MyGUI 3.4.3 (MIT licence) as OpenMW 0.52.0 uses it, with `messages.patch`. Unofficial, made for the MorUI mod.

It replaces the file of the same name in the folder of OpenMW for Windows. Without a mod that asks for messages nothing changes.

For mods: create a `TextEdit` whose text is `mygui:messages`. Its `textChanged` receives `mygui:ready` and then the text of every message
box. The layout `openmw_messagebox.layout` has to give the widget `message` the user string `LuaMessage`; the box of the game is transparent then.
