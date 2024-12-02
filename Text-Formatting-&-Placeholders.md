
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