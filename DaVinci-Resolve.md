# DaVinci Resolve

## Media Page
```
# MACROPAD Hotkeys: DaVinci Resolve Media Page

from adafruit_hid.keycode import Keycode
from adafruit_hid.consumer_control_code import ConsumerControlCode
from consumer import Toolbar
from sleep import Sleep
from mouse import Mouse

app = {
    'name' : 'DV Resolve [Media]',
    'order': 0,
    'timeout': 600,
    'launch': 
        (0x000000, None, [Keycode.LEFT_SHIFT, Keycode.ONE]),
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x090910, 'Vol -', Toolbar(ConsumerControlCode.VOLUME_DECREMENT)),
        (0x202060, 'Mute', Toolbar(ConsumerControlCode.MUTE)),
        (0x090910, 'Vol +', Toolbar(ConsumerControlCode.VOLUME_INCREMENT)),
        # 2nd row ----------
        (0x201000, '<<', 'j'),
        (0xA09000, '>||', Keycode.SPACE),
        (0x201000, '>>', 'l' ),
        # 3rd row ----------
        (0x209000, 'SubClip', [Keycode.OPTION, Keycode.B]),
        (0xA09000, ' [*] ', 'k'),
        (0x209000, ' ', []),
        # 4th row ----------
        (0xA52226, 'In', 'i'),
        (0x550206, 'Clear', [Keycode.OPTION, 'x']),
        (0xA52226, 'Out', 'o'),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, -1)]),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, 1)]),
    ]
}
```

## Photo Page
```
# MACROPAD Hotkeys: DaVinci Resolve Photo Page

from adafruit_hid.keycode import Keycode
from adafruit_hid.consumer_control_code import ConsumerControlCode
from consumer import Toolbar
from sleep import Sleep
from mouse import Mouse

app = {
    'name' : 'DV Resolve [Photo]',
    'order': 0,
    'timeout': 600,
    'launch': 
        (0x000000, None, [Keycode.LEFT_SHIFT, Keycode.TWO]),
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x090910, 'Vol -', Toolbar(ConsumerControlCode.VOLUME_DECREMENT)),
        (0x202060, 'Mute', Toolbar(ConsumerControlCode.MUTE)),
        (0x090910, 'Vol +', Toolbar(ConsumerControlCode.VOLUME_INCREMENT)),
        # 2nd row ----------
        (0x201000, '<<', 'j'),
        (0xA09000, '>||', Keycode.SPACE),
        (0x201000, '>>', 'l' ),
        # 3rd row ----------
        (0x209000, 'Captur', Keycode.C),
        (0x209000, ' ', []),
        (0x209000, ' ', []),
        # 4th row ----------
        (0xA52226, 'Good', Keycode.S),
        (0x209000, ' ', []),
        (0xA52226, 'Reject', Keycode.X),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, -1)]),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, 1)]),
    ]
}
```

## Cut Page
```
# MACROPAD Hotkeys: DaVinci Resolve Cut Page

from adafruit_hid.keycode import Keycode
from adafruit_hid.consumer_control_code import ConsumerControlCode
from consumer import Toolbar
from sleep import Sleep
from mouse import Mouse

app = {
    'name' : 'DV Resolve [Cut]',
    'order': 1,
    'timeout': 600,
    'launch': 
        (0x000000, None, [Keycode.LEFT_SHIFT, Keycode.THREE]),
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x090910, 'Vol -', Toolbar(ConsumerControlCode.VOLUME_DECREMENT)),
        (0x202060, 'Mute', Toolbar(ConsumerControlCode.MUTE)),
        (0x090910, 'Vol +', Toolbar(ConsumerControlCode.VOLUME_INCREMENT)),
        # 2nd row ----------
        (0x201000, '<<', 'j'),
        (0xA09000, '>||', Keycode.SPACE),
        (0x201000, '>>', 'l' ),
        # 3rd row ----------
        (0x209000, 'Prev', Keycode.UP_ARROW),
        (0xA09000, ' [*] ', 'k'),
        (0x209000, 'Next', Keycode.DOWN_ARROW),
        # 4th row ----------
        (0xA52226, 'In', 'i'),
        (0x550206, 'Clear', [Keycode.OPTION, 'x']),
        (0xA52226, 'Out', 'o'),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, -1)]),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, 1)]),
    ]
}
```

## Edit Page
```
# MACROPAD Hotkeys: DaVinci Resolve Edit Page

from adafruit_hid.keycode import Keycode
from sleep import Sleep
from mouse import Mouse

app = {
    'name' : 'DV Resolve [Edit]',
    'order': 2,
    'timeout': 600,
    'launch': 
        (0x000000, None, [Keycode.LEFT_SHIFT, Keycode.FOUR]),
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x090910, '- ', [Keycode.COMMAND, '-']),
        (0x202060, 'Zoom', [Keycode.LEFT_SHIFT, 'z']),
        (0x090910, ' +', [Keycode.COMMAND, '=']),
        # 2nd row ----------
        (0x201000, '<<', 'j'),
        (0xA09000, '>||', Keycode.SPACE),
        (0x201000, '>>', 'l' ),
        # 3rd row ----------
        (0x209000, 'Prev', Keycode.UP_ARROW),
        (0xA09000, ' [*] ', 'k'),
        (0x209000, 'Next', Keycode.DOWN_ARROW),
        # 4th row ----------
        (0xA52226, 'In', 'i'),
        (0x550206, 'Clear', [Keycode.OPTION, 'x']),
        (0xA52226, 'Out', 'o'),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, -1)]),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, 1)]),
    ]
}
```

## Fusion Page
```
# MACROPAD Hotkeys: DaVinci Resolve Fusion Page

from adafruit_hid.keycode import Keycode
from sleep import Sleep
from mouse import Mouse

app = {
    'name' : 'DV Resolve [Fusion]',
    'order': 3,
    'timeout': 600,
    'launch': 
        (0x000000, None, [Keycode.LEFT_SHIFT, Keycode.FIVE]),
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x090910, '- ', [Keycode.COMMAND, '-']),
        (0x202060, 'Zoom', [Keycode.LEFT_SHIFT, 'z']),
        (0x090910, ' +', [Keycode.COMMAND, '=']),
        # 2nd row ----------
        (0x201000, '<<', 'j'),
        (0xA09000, '>||', Keycode.SPACE),
        (0x201000, '>>', 'l' ),
        # 3rd row ----------
        (0x209000, 'Prev', [Keycode.COMMAND, '[']),
        (0xA09000, ' ', []),
        (0x209000, 'Next', [Keycode.COMMAND, ']']),
        # 4th row ----------
        (0xA52226, 'Search', [Keycode.LEFT_SHIFT, Keycode.SPACE]),
        (0x550206, ' ', []),
        (0xA52226, ' ', []),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, -1)]),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, 1)]),
    ]
}
```

## Color Page
```
# MACROPAD Hotkeys: DaVinci Resolve Color Page

from adafruit_hid.keycode import Keycode
from sleep import Sleep
from mouse import Mouse

app = {
    'name' : 'DV Resolve [Color]',
    'order': 4,
    'timeout': 600,
    'launch': 
        (0x000000, None, [Keycode.LEFT_SHIFT, Keycode.SIX]),
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x090910, '- ', [Keycode.COMMAND, '-']),
        (0x202060, 'Zoom', [Keycode.LEFT_SHIFT, 'z']),
        (0x090910, ' +', [Keycode.COMMAND, '=']),
        # 2nd row ----------
        (0x201000, '<<', 'j'),
        (0xA09000, '>||', Keycode.SPACE),
        (0x201000, '>>', 'l' ),
        # 3rd row ----------
        (0x209000, 'Prev', Keycode.UP_ARROW),
        (0xA09000, ' [*] ', 'k'),
        (0x209000, 'Next', Keycode.DOWN_ARROW),
        # 4th row ----------
        (0x551A8^6, '+Srial ^', [Keycode.OPTION, Keycode.S]),
        (0xA52226, 'DisNode', [Keycode.COMMAND, Keycode.D]),
        (0x550206, ' Bypass', [Keycode.LEFT_SHIFT, Keycode.D]),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, -1)]),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, 1)]),
    ]
}
```

## Fairlight Page
```
# MACROPAD Hotkeys: DaVinci Resolve Fairlight Page

from adafruit_hid.keycode import Keycode
from sleep import Sleep
from mouse import Mouse

app = {
    'name' : 'DV Resolve [Fairlight]',
    'order': 5,
    'timeout': 600,
    'launch': 
        (0x000000, None, [Keycode.LEFT_SHIFT, Keycode.SEVEN]),
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x090910, '- ', [Keycode.COMMAND, '-']),
        (0x202060, 'Zoom', [Keycode.LEFT_SHIFT, 'z']),
        (0x090910, ' +', [Keycode.COMMAND, '=']),
        # 2nd row ----------
        (0x201000, '<<', 'j'),
        (0xA09000, '>||', Keycode.SPACE),
        (0x201000, '>>', 'l' ),
        # 3rd row ----------
        (0x209000, 'Prev', Keycode.UP_ARROW),
        (0xA09000, ' [*] ', 'k'),
        (0x209000, 'Next', Keycode.DOWN_ARROW),
        # 4th row ----------
        (0xA52226, 'In', 'i'),
        (0x550206, 'Clear', [Keycode.OPTION, 'x']),
        (0xA52226, 'Out', 'o'),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, -1)]),
        (0x000000, None, [Keycode.COMMAND, Mouse(Mouse.WHEEL, 1)]),
    ]
}
```