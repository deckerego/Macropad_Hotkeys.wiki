# Audio Engineering

## Audacity
```
# MACROPAD Hotkeys: Audacity global shortcuts
# https://manual.audacityteam.org/man/keyboard_shortcut_reference.html

from adafruit_hid.keycode import Keycode
from sleep import Sleep

app = {
    'name' : 'Audacity',
    'timeout': 600,
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x187500, '- ', [Keycode.COMMAND, Keycode.THREE]),
        (0x209000, 'Zoom', [Keycode.COMMAND, 'f']),
        (0x187500, ' +', [Keycode.COMMAND, Keycode.ONE]),
        # 2nd row ----------
        (0x201000, '|<', Keycode.HOME),
        (0xA09000, '>||', Keycode.SPACE),
        (0x201000, '>|', Keycode.END ),
        # 3rd row ----------
        (0xA09000, 'Mute', [Keycode.LEFT_SHIFT, 'u']),
        (0x540908, ' Rec ', 'r'),
        (0x540908, 'RecNew', [Keycode.LEFT_SHIFT, 'r']),
        # 4th row ----------
        (0x202060, 'Undo', [Keycode.COMMAND, 'z']),
        (0x202060, 'Redo', [Keycode.COMMAND, 'r']),
        (0xA09000, 'Solo', [Keycode.LEFT_SHIFT, 's']),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, ','),
        (0x000000, None, '.'),
    ]
}
```

# Music DAWs

## MIDI Drum Kit
```
# MACROPAD Hotkeys: Drum Kit
# https://en.wikipedia.org/wiki/General_MIDI#Percussion

from midi import Midi
from sleep import Sleep

app = {
    'name' : 'Drum Kit',
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x544408, 'HatFot', Midi(44)),
        (0x544408, 'HatCls', Midi(42)),
        (0x544408, 'HatOpn', Midi(46)),
        # 2nd row ----------
        (0x04541B, 'XStick', Midi(37)),
        (0x095E06, 'Snare',  Midi(38)),
        (0x04541B, 'Rod',    Midi(91)),
        # 3rd row ----------
        (0x000754, 'FlorTom', Midi(43)),
        (0x000754, 'LowTom',  Midi(47)),
        (0x000754, 'HiTom',   Midi(48)),
        # 4th row ----------
        (0x540908, 'Bass',    Midi(35)),
        (0x540908, 'Kick',    Midi(36)),
        (0x04541B, 'Cowbell', Midi(56)),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, []),
        (0x000000, None, []),
    ]
}
```

## GarageBand Macros
```
# MACROPAD Hotkeys: GarageBand Hotkeys

from adafruit_hid.keycode import Keycode
from adafruit_hid.consumer_control_code import ConsumerControlCode
from consumer import Toolbar
from sleep import Sleep

app = {
    'name' : 'GarageBand',
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x034E59, 'Score',     Keycode.N),
        (0x000754, 'Smart Ctl', Keycode.B),
        (0x4F0354, 'Roll',      Keycode.P),
        # 2nd row ----------
        (0x04541B, 'Begin', Keycode.ENTER                ),
        (0x540908, 'Rec',   Keycode.R                    ),
        (0x544408, 'End',   Keycode.OPTION, Keycode.ENTER),
        # 3rd row ----------
        (0x04541B, 'Back',       Keycode.COMMA   ),
        (0x5E143E, 'Play/Pause', Keycode.SPACEBAR),
        (0x544408, 'Fwd',        Keycode.PERIOD  ),
        # 4th row ----------
        (0x080F54, 'Vol-', Toolbar(ConsumerControlCode.VOLUME_DECREMENT)),
        (0x000000, 'Mute', Toolbar(ConsumerControlCode.MUTE)),
        (0x080F54, 'Vol+', Toolbar(ConsumerControlCode.VOLUME_INCREMENT)),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, Toolbar(ConsumerControlCode.VOLUME_DECREMENT)),
        (0x000000, None, Toolbar(ConsumerControlCode.VOLUME_INCREMENT)),
    ]
}
```