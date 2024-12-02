
## Configuration Guide

HoloDisplays uses JSON configuration files organized in three main categories: displays, holograms, and animations. Each type has its own directory and specific configuration format. The configuration files support JSON5 parsing while maintaining compatibility with standard JSON, which means you can use additional JSON5 features such as:

- Comments (both single-line `//` and multi-line `/* */`)
- Trailing commas in objects and arrays
- Unquoted property names
- Single quotes for strings
- Multi-line strings
- Hexadecimal numbers
- Infinity, -Infinity, NaN, and -0
- Numbers can include underscores as separators

For example, both of these configurations are valid:

Standard JSON:
```json
{
    "type": "text",
    "lines": [
        "Line 1",
        "Line 2"
    ],
    "lineWidth": 200,
    "backgroundColor": "FF800000"
}
```

Using JSON5 features:
```json5
{
    // Display configuration
    type: 'text',  // Unquoted property name and single quotes
    lines: [
        'Line 1',
        'Line 2',  // Trailing comma
    ],
    lineWidth: 200,  // Number with separator
    backgroundColor: 'FF800000',  /* Multi-line
                                 comment */
}
```

### Display Configuration
Located in `config/holodisplays/displays/*.json`

Displays define individual elements that can be used across multiple holograms. Each display file contains common properties that can override the parent hologram's properties, allowing for fine-grained control of individual displays within a hologram.

```json5
{
    "type": "text|item|block",
    // Common properties for all types
    // These properties will override the parent hologram's settings if specified
    "scale": [1.0, 1.0, 1.0],     // Overrides hologram's scale [x, y, z]
    "billboardMode": "FIXED|VERTICAL|HORIZONTAL|CENTER",  // Overrides hologram's billboard mode
    "rotation": [0.0, 0.0, 0.0],   // Overrides hologram's rotation [pitch, yaw, roll]
    // Type-specific properties examples are below...
}
```

#### Text Display Properties
```json
{
    "type": "text",
    "lines": [
        "Line 1",
        "Line 2"
    ],
    "lineWidth": 200,
    "backgroundColor": "FF800000",
    "textOpacity": 255,
    "shadow": true,
    "seeThrough": false,
    "alignment": "LEFT|CENTER|RIGHT"
}
```

#### Text Display Properties Explained:
- `lines`: Array of text lines to display (supports formatting tags)
- `lineWidth`: Maximum width of text lines in pixels
- `backgroundColor`: Background color in hex format (ARGB)
- `textOpacity`: Text opacity from 0-255
- `shadow`: Whether to render text shadow
- `seeThrough`: Whether text can be seen through blocks
- `alignment`: Text alignment ("LEFT", "CENTER", or "RIGHT")

#### Item Display Properties
```json
{
    "type": "item",
    "id": "minecraft:diamond_sword",
    "displayType": "ground|fixed|head|firstperson_lefthand|firstperson_righthand|thirdperson_lefthand|thirdperson_righthand"
}
```

#### Item Display Properties Explained:
- `id`: Minecraft item identifier (e.g., "minecraft:diamond_sword")
- `displayType`: How the item is rendered:
  - `ground`: As dropped on ground
  - `fixed`: Static position
  - `head`: As if worn on head
  - `firstperson_lefthand`: First-person left hand view
  - `firstperson_righthand`: First-person right hand view
  - `thirdperson_lefthand`: Third-person left hand view
  - `thirdperson_righthand`: Third-person right hand view

#### Block Display Properties
```json
{
    "type": "block",
    "id": "minecraft:grass_block"
}
```

#### Block Display Properties Explained:
- `id`: Minecraft block identifier (e.g., "minecraft:grass_block")

### Hologram Configuration
Located in `config/holodisplays/holograms/*.json`

Holograms are containers that position and organize displays. Configuration format:

```json5
{
    "displays": [
        {
            "name": "welcome",     // References a display
            "offset": [0.0, 0.0, 0.0]  // Position offset [x, y, z]
        }
    ],
    "position": {
        "world": "minecraft:world",
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    },
    "rotation": [0.0, 0.0, 0.0],    // [pitch, yaw, roll]
    "scale": [1.0, 1.0, 1.0],       // [x, y, z]
    "billboardMode": "CENTER",
    "updateRate": 20,
    "viewRange": 16.0
}
```

Properties explained:
- `displays`: Array of display references with their offsets
- `position`: World location coordinates
- `rotation`: Hologram orientation [pitch, yaw, roll]
- `scale`: Overall size multiplier [x, y, z]
- `billboardMode`: How the hologram faces the player
- `updateRate`: Update frequency in ticks
- `viewRange`: Maximum viewing distance

### Animation Configuration
Located in `config/holodisplays/animations/*.json`

Animations define dynamic content for text displays. Configuration format:

```json
{
    "frames": [
        "Frame 1 content",
        "Frame 2 content",
        "<red>Supports</red> <gradient:#FF0000:#00FF00>formatting</gradient>"
    ],
    "interval": 20
}
```

Properties explained:
- `frames`: Array of text content for each frame
- `interval`: Time between frames in ticks (20 ticks = 1 second)

To use animations in text displays, reference them using the `<animation:name>` tag:
```json
{
    "type": "text",
    "lines": [
        "<animation:welcome>",
        "Static text with <animation:colors>"
    ]
}
```