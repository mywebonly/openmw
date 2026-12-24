# MyGUIEngine.dll that hands messages to Lua

MyGUI 3.4.3 (MIT licence) as OpenMW 0.52.0 uses it, with `messages.patch`. Unofficial, made for the MorUI mod.

It replaces the file of the same name in the folder of OpenMW for Windows. Without a mod that asks for messages nothing changes.

For mods: create a `TextEdit` whose text is `mygui:messages`. Its `textChanged` receives `mygui:ready` and then the text of every message
box. The layout `openmw_messagebox.layout` has to give the widget `message` the user string `LuaMessage`; the box of the game is transparent then.

For layouts: a widget with the user string `ChildrenBottom` keeps the children that the game places in it at the bottom, so many pixels above its lower
edge, whatever height the game asks for. The buttons of the main menu use it: in a pause they stand where they stand at the start of the game.
A `TextEdit` whose text is `mygui:features` receives `mygui:children-bottom` if the library can do this.
