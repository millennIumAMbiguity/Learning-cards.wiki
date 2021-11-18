## Files

`/Files`<br>
Files is similar to the [mods](#mods) directory,
but the mods in this directory cannot be disabled in the content manager.
Additionally, the `UISchema.xsd` file is located there.

## Mods

`/mods`<br>
The mods directory contains all the mods that are available to enable and disables in the content manager.
To force enable content, the user can place the mod in the [Files](#files) directory.

## Mod structure
For a valid mod, its required that the following statements are true:
1. All of the mod's content is located in a folder with a unique name.
2. The mod folder is located in the [mods](#mods) or [Files](#files) directory.
3. The mod folder contains a file named [`version.json`](#version-json).
4. [`version.json`](#version-json) contains all following properties: "title", "version", and "gameVersion".

## Version (json)

The version file is a file that tracks some properties for a mod, the file is stored in `/mods/<My Mod>/version.json` or `/Files/<My Mod>/version.json`.

property name | type   |    default    | description
:-----------: | :----: | :-----------: | :---
title         | string | null          | Mod title.
version       | string | null          | Mod version.
gameVersion   | string | null          | Target engine build version.
xml           | string | "Layouts.xml" | [Layout XML](#layout-xml) file name.
script        | string | "script.txt"  | Mod [script](https://github.com/millennIumAMbiguity/Learning-cards/wiki/Reference) file name.

## layout (XML)

The file `Layouts.xml` can be stored under a mod folder with its location and name specified in [`version.json`](#version-json).

Every `layout` element will be its on layout object, these are essentially prefabs used to create UI elements.<br>
The layout elements requires the attributes `name` and `type`.

```xml
<layout name="BaseCard" type="card"
        width="300" height="150">
    <fill color="#C8C8C8"/>
    <outline color="#000000" width="2"/>
    <rect anchorsMinX="0" anchorsMinY="0" anchorsMaxX="1" anchorsMaxY="1" width="0" height="0">
        <text>&lt;align="center"&gt;Hello World!</text>
    </rect>
</layout>
```
