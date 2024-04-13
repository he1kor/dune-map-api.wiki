# Overview
Class TilesetProperties can be load from corresponding JSON file with load(const char filename[]) function from the header tileset_json_i.h.

## JSON
JSON file consist of multiple map blocks:

### Size

Used to configure size of tileset. Original game has always 800.

Syntax:
`"size": int`

### CompatibilityTypes

Used to list all possible compatibility types of tileset. If you add any your compatibility type, you should also add it to this list.

Syntax:
`"compatibilityTypes": [string]`

### Palette

Used to list all materials for palette random pick. Usually used for only plain tiles with same functionality.

Syntax:
```
"palette": {
   material_name: {
       "x": int,
       "y": int,
       "width": int,
       "height": int,
       "compatibility": string}
}
```

### Blocks

Used to list all block groups, that contain some blocks - very related to each other tiles which should always be placed together in the same order. Used for some algorithms.

Syntax:
```
"blocks": {
    block_group_name: [
        {
            "x": int,
            "y": int,
            "width": int,
            "height": int,
            "compatibility_up": [string],
            "compatibility_left": [string],
            "compatibility_right": [string],
            "compatibility_bottom": [string]
        }
    ]
}
```