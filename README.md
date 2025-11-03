# Auto Paladin WS

Automatic weaponskill execution for Paladin at configurable TP thresholds with real-time status display.

## Features

- Automatically executes weaponskills when TP threshold is reached
- Real-time on-screen display showing current TP and settings
- Configurable TP threshold (default: 3000)
- Configurable cooldown between weaponskills
- Support for all Paladin-accessible sword weaponskills
- Easy-to-use command shortcuts

## Installation

1. Place the `auto_paladin_ws` folder in your `Windower/addons/` directory
2. Load the addon: `//lua load auto_paladin_ws`
3. (Optional) Add to your auto-load configuration

## Usage

### Basic Commands

```
//apws <weaponskill>    - Set the weaponskill to use
//pldws <weaponskill>   - Alternative command
//apws status           - Show current settings
```

### Supported Weaponskills

#### Basic Sword Weaponskills
- `fast` - Fast Blade
- `burning` - Burning Blade
- `redlotus` or `rlb` - Red Lotus Blade
- `flat` - Flat Blade
- `shining` - Shining Blade

#### Advanced Sword Weaponskills
- `seraph` - Seraph Blade
- `circle` - Circle Blade
- `spirits` - Spirits Within
- `vorpal` - Vorpal Blade
- `swift` - Swift Blade

#### Quest/Merit Weaponskills
- `savage` - Savage Blade (Quest)
- `req` - Requiescat (Merit)

#### Special Weaponskills
- `knights` or `kor` - Knights of Round (Relic)
- `chant` - Chant du Cygne (Empyrean)
- `atonement` - Atonement (Mythic - Paladin only)
- `imperator` - Imperator (Prime)
- `uriel` - Uriel Blade (Campaign)

### Examples

```
//apws savage           - Use Savage Blade
//apws chant            - Use Chant du Cygne
//apws atonement        - Use Atonement (Paladin mythic WS)
//apws status           - Show current settings
```

## Configuration

Edit the following variables in `auto_paladin_ws.lua`:

```lua
local tp_threshold  = 3000    -- TP threshold to execute WS
local ws_name       = 'Savage Blade'  -- Default weaponskill
local ws_cooldown   = 1.0     -- Cooldown in seconds between WS
```

## Display Window

The addon shows a draggable status window with:
- Current weaponskill
- TP threshold setting
- Current TP value

You can drag the window to reposition it on your screen.

## Notes

- The addon only fires weaponskills when you are engaged (status == 1)
- Cooldown prevents spamming weaponskills
- Works with all Paladin-accessible sword weaponskills
- Full weaponskill names are also supported (e.g., "Savage Blade")

## Version History

### v2.1 (2025-11-03)
- Updated to include all Paladin-accessible sword weaponskills
- Removed duplicate shortcuts
- Added support for Relic, Empyrean, Mythic, Prime, and Campaign weaponskills
- Updated author information
- Improved weaponskill mapping

### v2.0
- Initial version with status display
- Basic weaponskill automation
- Configurable TP threshold

## Author

TheGwardian

## License

Free to use and modify for personal use.
