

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