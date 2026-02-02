# Gaming Macros

## No Man's Sky
```
# MACROPAD Hotkeys: No Man's Sky

from adafruit_hid.keycode import Keycode
from adafruit_hid.mouse import Mouse as MouseCode
from mouse import Mouse
from sleep import Sleep

app = {
    'name' : 'No Man\'s Sky',
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x544408, 'G Map', Keycode.M         ),
        (0x095E06, 'Boost', Keycode.LEFT_SHIFT),
        (0x540908, 'Pulse', Keycode.SPACE     ),
        # 2nd row ----------
        (0x000754, 'Prev ',  Keycode.PERIOD                ),
        (0x540908, 'Target', Mouse(MouseCode.MIDDLE_BUTTON)),
        (0x000754, 'Next ',  Keycode.COMMA                 ),
        # 3rd row ----------
        (0x034E59, 'Scan ',  Keycode.C),
        (0x505050, 'Light',  Keycode.T),
        (0x4F0354, 'HUD  ',  Keycode.H),
        # 4th row ----------
        (0x095E06, 'Quick', Keycode.X),
        (0x000000, '     ', []),
        (0x095E06, 'Build', Keycode.Z),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, []),
        (0x000000, None, []),
    ]
}
```

## Baldur's Gate III
```
# MACROPAD Hotkeys: BG3 Navigation Hotkeys

from adafruit_hid.keycode import Keycode

app = {
    'name' : 'BG3 Navigate',
    'timeout': 1800,
    'order': 0,
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x544408, 'Inven',  Keycode.I),
        (0x095E06, 'Journl', Keycode.J),
        (0x540908, 'Map',    Keycode.M),
        # 2nd row ----------
        (0x000754, 'Alchmy', Keycode.H),
        (0x540908, 'Sheets', Keycode.N),
        (0x000754, 'Spells', Keycode.K),
        # 3rd row ----------
        (0x034E59, 'Label ', Keycode.ALT),
        (0x505050, 'Tactic', Keycode.O),
        (0x4F0354, 'Center', Keycode.HOME),
        # 4th row ----------
        (0x095E06, 'Save', Keycode.F5),
        (0x000000, '     ', []),
        (0x095E06, 'Load', Keycode.F8),
        # Rotary Encoder ---
        (0x000000, None, Keycode.TAB),
        (0x000000, None, '['),
        (0x000000, None, ']'),
    ]
}
```

```
# MACROPAD Hotkeys: BG3 Item Slots

from adafruit_hid.keycode import Keycode

app = {
    'name' : 'BG3 Item Slots',
    'timeout': 1800,
    'order': 1,
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x544408, ' [1] ', 1),
        (0x544408, ' [2] ', 2),
        (0x544408, ' [3] ', 3),
        # 2nd row ----------
        (0x085444, ' [4] ', 4),
        (0x085444, ' [5] ', 5),
        (0x085444, ' [6] ', 6),
        # 3rd row ----------
        (0x440854, ' [7] ', 7),
        (0x440854, ' [8] ', 8),
        (0x440854, ' [9] ', 9),
        # 4th row ----------
        (0x544408, ' [10]', 0),
        (0x544408, ' [11]', '-'),
        (0x544408, ' [12]', '='),
        # Rotary Encoder ---
        (0x000000, None, Keycode.I),
        (0x000000, None, '['),
        (0x000000, None, ']'),
    ]
}
```