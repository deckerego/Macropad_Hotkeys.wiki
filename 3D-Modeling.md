# 3D Modeling and Printing

## Blender Navigation
```
# MACROPAD Hotkeys: Blender

from adafruit_hid.keycode import Keycode
from sleep import Sleep

app = {
    'name' : 'Blender',
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x0A3B66, 'Top   ',  Keycode.KEYPAD_SEVEN),
        (0x663F00, 'Rot/\\ ', Keycode.KEYPAD_EIGHT),
        (0x000000, '      ',  Keycode.KEYPAD_NINE ),
        # 2nd row ----------
        (0x663F00, 'Rot < ', Keycode.KEYPAD_FOUR),
        (0x660556, 'Persp ', Keycode.KEYPAD_FIVE),
        (0x663F00, 'Rot > ', Keycode.KEYPAD_SIX ),
        # 3rd row ----------
        (0x0A3B66, 'Front ', Keycode.KEYPAD_ONE  ),
        (0x663F00, 'Rot\/ ', Keycode.KEYPAD_TWO  ),
        (0x0A3B66, 'Side  ', Keycode.KEYPAD_THREE),
        # 4th row ----------
        (0x660556, 'Camera', Keycode.KEYPAD_ZERO ),
        (0x20660A, 'Zoom +', Keycode.KEYPAD_PLUS ),
        (0x20660A, 'Zoom -', Keycode.KEYPAD_MINUS),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, Keycode.KEYPAD_MINUS),
        (0x000000, None, Keycode.KEYPAD_PLUS),
    ]
}
```

## PrusaSlicer
```
# MACROPAD Hotkeys: PrusaSlicer

from adafruit_hid.keycode import Keycode
from adafruit_hid.mouse import Mouse
from sleep import Sleep

app = {
    'name' : 'PrusaSlicer',
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x0A3B66, 'Bed',  Keycode.B),
        (0x663F00, 'Camera', Keycode.K),
        (0x0A3B66, 'Object', Keycode.Z),
        # 2nd row ----------
        (0x663F00, 'Measure', Keycode.U),
        (0x660556, ' Arrange', Keycode.D),
        (0x663F00, 'Slice', [Keycode.COMMAND, Keycode.SIX]),
        # 3rd row ----------
        (0x0A3B66, 'Face', Keycode.F  ),
        (0x663F00, 'Cut', Keycode.C  ),
        (0x0A3B66, 'Supports', Keycode.L),
        # 4th row ----------
        (0x20660A, 'Move', Keycode.M ),
        (0x660556, 'Scale', Keycode.S ),
        (0x20660A, 'Rotate', Keycode.R),
        # Rotary Encoder ---
        (0x000000, None, Keycode.B),
        (0x000000, None, Keycode.I),
        (0x000000, None, Keycode.O),
    ]
}
```