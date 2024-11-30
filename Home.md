

# HoloDisplays Documentation

## Table of Contents
1. [Getting Started](#getting-started)
2. [Directory Structure](#directory-structure)
3. [Configuration Guide](#configuration-guide)
4. [Commands](#commands)
5. [Text Formatting & Placeholders](#text-formatting--placeholders)

## Getting Started

HoloDisplays is a performance-focused hologram mod that uses packets and Minecraft's display entities to create virtual displays. Since it's entirely packet-based and doesn't spawn actual entities in the world, it provides excellent performance while letting you create awesome visual displays on your server.

## Directory Structure

After first run, HoloDisplays will create the following directory structure:
```
config/
  └── HoloDisplays/
      ├── displays/     # Individual display configurations
      │   └── welcome.json
      ├── holograms/    # Hologram configurations
      │   └── spawn.json
      └── animations/   # Animation configurations
```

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

## Commands

HoloDisplays uses a command structure based on `/holo`, `/holodisplays`, or `/hd`.

### Interactive Chat Menu
Running just `/holo`, `/holodisplays`, or `/hd` opens an interactive chat menu that allows you to navigate through all available commands and features by clicking on menu items. This provides a user-friendly way to manage holograms and displays without memorizing commands.

Each command also has its own interactive menu when executed. For example:
- `/holo list hologram` opens a paginated menu showing all holograms with clickable entries
- `/holo edit hologram <name>` opens a menu with all editable properties
- `/holo edit display <name>` shows a type-specific menu (text/item/block) with relevant options

### Create Commands
```
/holo create hologram <name>                    # Create new hologram at your position
/holo create display text <name> <content>      # Create text display
/holo create display <hologram> text <name> <content>  # Create and add to hologram
/holo create display item <name> <itemId>       # Create item display
/holo create display <hologram> item <name> <itemId>   # Create and add to hologram
/holo create display block <name> <blockId>     # Create block display
/holo create display <hologram> block <name> <blockId> # Create and add to hologram
```
Each creation command will open an edit menu for the newly created element.

### Edit Commands

#### Hologram Editing
```
/holo edit hologram <name>                      # Open hologram edit menu
/holo edit hologram <name> scale <x> <y> <z>    # Set hologram scale
/holo edit hologram <name> billboard <mode>     # Set billboard mode
/holo edit hologram <name> updateRate <ticks>   # Set update rate (min 20)
/holo edit hologram <name> viewRange <blocks>   # Set view range (1-128)
/holo edit hologram <name> rotation <pitch> <yaw> <roll>  # Set rotation
```

#### Display Editing
```
/holo edit display <name>                       # Open display edit menu

# Common Properties
/holo edit display <name> scale <x> <y> <z>     # Set display scale
/holo edit display <name> scale reset           # Reset to hologram scale
/holo edit display <name> billboard <mode>      # Set billboard mode
/holo edit display <name> billboard reset       # Reset to hologram mode
/holo edit display <name> rotation <pitch> <yaw> <roll>  # Set rotation
/holo edit display <name> rotation reset        # Reset to hologram rotation

# Text Display Properties
/holo edit display <name> text line add <content>      # Add text line
/holo edit display <name> text line <index> <content>  # Edit text line
/holo edit display <name> text line delete <index>     # Delete text line
/holo edit display <name> text lineWidth <width>       # Set line width (1-200)
/holo edit display <name> text backgroundColor <color> [opacity]  # Set background
/holo edit display <name> text backgroundColor default  # Reset background
/holo edit display <name> text textOpacity <1-100>     # Set text opacity
/holo edit display <name> text shadow <true|false>     # Toggle text shadow
/holo edit display <name> text seeThrough <true|false> # Toggle see-through
/holo edit display <name> text alignment <left|center|right>  # Set text alignment

# Item Display Properties
/holo edit display <name> item id <itemId>      # Set item type
/holo edit display <name> item displayType <type>  # Set display type

# Block Display Properties
/holo edit display <name> block id <blockId>    # Set block type
```

### Line Commands
```
/holo line <hologram> add <display>             # Add display to hologram
/holo line <hologram> remove <index>            # Remove line from hologram
/holo line <hologram> offset <index> <x> <y> <z>  # Set display offset
```

### List Commands
```
/holo list hologram [page]                      # List all holograms
/holo list display [page]                       # List all displays
```

### Other Commands
```
/holo move <name>                               # Move hologram to your position
/holo move <name> <x> <y> <z>                  # Move hologram to coordinates
/holo delete hologram <name> [confirm]          # Delete hologram
/holo delete display <name> [confirm]           # Delete display
/holo reload                                    # Reload all configurations
```

## Text Formatting & Placeholders

HoloDisplays supports rich text formatting and dynamic placeholders through integration with the Text Placeholder API mod.

### Text Formatting
The mod uses QuickText Format, a tag-based formatting system for text styling. For a complete guide on all available formatting options, please refer to the [QuickText Format Documentation](https://placeholders.pb4.eu/user/quicktext/).

#### Basic Formatting Examples
```
# Colors
<red>Red Text</red>
<blue>Blue Text</blue>
<color #FF3333>Custom Color</color>

# Styles
<bold>Bold Text</bold>
<italic>Italic Text</italic>

# Advanced Formatting
<gradient #FF0000 #00FF00>Gradient Text</gradient>
<rainbow>Rainbow Text</rainbow>
```

### Placeholders
The mod supports dynamic content through placeholders that automatically update based on server/player state. For a complete list of all available placeholders, please refer to the [Default Placeholders Documentation](https://placeholders.pb4.eu/user/default-placeholders/).

#### Common Examples
```
# Player Information
Player: %player:displayname%
Position: %player:pos_x%, %player:pos_y%, %player:pos_z%
Health: %player:health%

# Server Statistics
Online Players: %server:online%/%server:max_players%
TPS: %server:tps_colored%
Memory: %server:used_ram%/%server:max_ram%

# Combined with QuickText Format
<gradient #FF0000 #00FF00>Welcome %player:displayname%!</gradient>
<aqua>Players Online: <yellow>%server:online%</yellow>/%server:max_players%</aqua>
<rainbow>Server TPS: %server:tps_colored%</rainbow>
```