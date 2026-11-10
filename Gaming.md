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
        (0x034E59, 'Label ', Keycode.COMMAND),
        (0x505050, 'Tactic', Keycode.O),
        (0x4F0354, 'Center', Keycode.HOME),
        # 3rd row ----------
        (0x000754, 'Jump', Keycode.Z),
        (0x540908, 'Sneak', Keycode.C),
        (0x000754, 'Throw', Keycode.X),
        # 4th row ----------
        (0x095E06, 'Save', Keycode.F5),
        (0x505050, 'Sheet', Keycode.N),
        (0x095E06, 'Alchmy', Keycode.H),
        # Rotary Encoder ---
        (0x000000, None, Keycode.TAB),
        (0x000000, None, '['),
        (0x000000, None, ']'),
    ]
}
```

```
# MACROPAD Hotkeys: BG3 Combat Hotkeys

from adafruit_hid.keycode import Keycode

app = {
    'name' : 'BG3 Combat',
    'timeout': 1800,
    'order': 1,
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x544408, 'Slot 1', Keycode.ONE),
        (0x544408, 'Slot 2', Keycode.TWO),
        (0x544408, 'Slot 3', Keycode.THREE),
        # 2#rd row ----------
        (0x034E59, 'Label ', Keycode.COMMAND),
        (0x505050, 'Tactic', Keycode.O),
        (0x4F0354, 'Center', Keycode.HOME),
        # 3th row ----------
        (0x000754, 'Jump', Keycode.Z),
        (0x540908, 'Sneak', Keycode.C),
        (0x000754, 'Throw', Keycode.X),
        # 4nd row ----------
        (0x034E59, 'DualW ', Keycode.R),
        (0x505050, 'WepSet', Keycode.F),
        (0x4F0354, 'Spells', Keycode.K),
        # Rotary Encoder ---
        (0x000000, None, Keycode.I),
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
    'order': 2,
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x544408, ' [1] ', Keycode.ONE),
        (0x544408, ' [2] ', Keycode.TWO),
        (0x544408, ' [3] ', Keycode.THREE),
        # 2nd row ----------
        (0x085444, ' [4] ', Keycode.FOUR),
        (0x085444, ' [5] ', Keycode.FIVE),
        (0x085444, ' [6] ', Keycode.SIX),
        # 3rd row ----------
        (0x440854, ' [7] ', Keycode.SEVEN),
        (0x440854, ' [8] ', Keycode.EIGHT),
        (0x440854, ' [9] ', Keycode.NINE),
        # 4th row ----------
        (0x544408, ' [10]', Keycode.ZERO),
        (0x544408, ' [11]', '-'),
        (0x544408, ' [12]', '='),
        # Rotary Encoder ---
        (0x000000, None, Keycode.I),
        (0x000000, None, '['),
        (0x000000, None, ']'),
    ]
}
```

# Classic Gaming

## Wing Commander I

[https://download.wcnews.com/files/manuals/Wing%20Commander%20-%20Reference%20Card.pdf](https://download.wcnews.com/files/manuals/Wing%20Commander%20-%20Reference%20Card.pdf)

```
# MACROPAD Hotkeys: Wing Commander

from adafruit_hid.keycode import Keycode

app = {
    'name' : 'Wing Commander',
    'timeout': 1800,
    'order': 3,
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x544408, 'Left ', Keycode.F2),
        (0x544408, 'Front', Keycode.F1),
        (0x544408, ' Right', Keycode.F3),
        # 2nd row ----------
        (0x085444, 'Chase', Keycode.F5),
        (0x085444, 'Battle', Keycode.F6),
        (0x085444, 'Tactic', Keycode.F7),
        # 3rd row ----------
        (0x440854, 'Speed+ ', Keycode.KEYPAD_PLUS),
        (0x440854, ' After ', Keycode.TAB),
        (0x440854, ' Speed-', Keycode.KEYPAD_MINUS),
        # 4th row ----------
        (0x544408, 'RollL ', Keycode.INSERT),
        (0x544408, 'Center', Keycode.KEYPAD_FIVE),
        (0x544408, ' RollR', Keycode.DELETE),
        # Rotary Encoder ---
        (0x000000, None, Keycode.W),
        (0x000000, None, Keycode.L),
        (0x000000, None, Keycode.G),
    ]
}
```