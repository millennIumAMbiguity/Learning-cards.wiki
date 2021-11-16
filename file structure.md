# File structure

---

## Files

---
Files is similar to the [mods](#mods) directory,
but the mods in this directory cannot be disabled in the content manager.
Additionally, the `UISchema.xsd` file is located there.
## mods

---
The mods directory contains all the mods that are available to enable and disables in the content manager.
To force enable content, the user can place the mod in the [Files](#files) directory.

## mod structure

---
For a valid mod, its required that the following statements are true:
1. All of the mod's content is located in a folder with a unique name.
2. The mod folder is located in the [mods](#mods) or [Files](#files) directory.
3. The mod folder contains a file named [`version.json`](#version-json).
4. [`version.json`](#version-json) contains all following properties: "title", "version", and "gameVersion".

## version (json)

property name | type |    default    | description
 :----------: | :----: | :-----------: | :---
    title     | string | null          | Mod title.
   version    | string | null          | Mod version.
 gameVersion  | string | null          | Target engine build version.
     xml      | string | "Layouts.xml" | UI Layout XML file name.
    script    | string | "script.txt"  | Mod script file name.
