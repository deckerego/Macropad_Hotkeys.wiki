# Office & Productivity Tools

## Media Keys
```
# MACROPAD Hotkeys: Media Keys (the alternate Fn keys)

from adafruit_hid.keycode import Keycode
from adafruit_hid.consumer_control_code import ConsumerControlCode
from consumer import Toolbar

app = {
    'name' : 'Media Keys',
    'timeout': 1800,
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x209000, ' |< ', [Toolbar(ConsumerControlCode.SCAN_PREVIOUS_TRACK)]),
        (0xA09000, ' >|| ', [Toolbar(ConsumerControlCode.PLAY_PAUSE)]),
        (0x209000, ' >| ', [Toolbar(ConsumerControlCode.SCAN_NEXT_TRACK)]),
        # 2nd row ----------
        (0x988800, ' << ', [Toolbar(ConsumerControlCode.REWIND)]),
        (0x201000, ' [] ', [Toolbar(ConsumerControlCode.STOP)]),
        (0x988800, ' >> ', [Toolbar(ConsumerControlCode.FAST_FORWARD)]),
        # 3rd row ----------
        (0xA52226, 'ScrShot', [Keycode.LEFT_SHIFT, Keycode.COMMAND, Keycode.FOUR]),
        (0x640A66, ' RecScr', [Keycode.LEFT_SHIFT, Keycode.COMMAND, Keycode.FIVE]),
        (0xA52226, ' ClpScr', [Keycode.CONTROL, Keycode.LEFT_SHIFT, Keycode.COMMAND, Keycode.FOUR]),
        # 4th row ----------
        (0x004166, 'Bright-', [Toolbar(ConsumerControlCode.BRIGHTNESS_DECREMENT)]),
        (0x080808, ' Lock ', [Keycode.LEFT_CONTROL, Keycode.COMMAND, Keycode.Q]),
        (0x004166, 'Bright+', [Toolbar(ConsumerControlCode.BRIGHTNESS_INCREMENT)]),
        # Rotary Encoder ---
        (0x000000, None, [Toolbar(ConsumerControlCode.MUTE)]),
        (0x000000, None, [Toolbar(ConsumerControlCode.VOLUME_DECREMENT)]),
        (0x000000, None, [Toolbar(ConsumerControlCode.VOLUME_INCREMENT)]),
    ]
}
```

## Number Pad
```
# MACROPAD Hotkeys: Universal Numpad

from adafruit_hid.keycode import Keycode
from sleep import Sleep

app = {
    'name' : 'Numpad',
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x004166, '7    ', Keycode.KEYPAD_SEVEN),
        (0x004166, '8    ', Keycode.KEYPAD_EIGHT),
        (0x004166, '9    ', Keycode.KEYPAD_NINE ),
        # 2nd row ----------
        (0x004166, '4    ', Keycode.KEYPAD_FOUR),
        (0x004166, '5    ', Keycode.KEYPAD_FIVE),
        (0x004166, '6    ', Keycode.KEYPAD_SIX ),
        # 3rd row ----------
        (0x004166, '1    ', Keycode.KEYPAD_ONE  ),
        (0x004166, '2    ', Keycode.KEYPAD_TWO  ),
        (0x004166, '3    ', Keycode.KEYPAD_THREE),
        # 4th row ----------
        (0x004166, '0    ', Keycode.KEYPAD_ZERO  ),
        (0x640A66, '.    ', Keycode.KEYPAD_PERIOD),
        (0x663F0A, 'ENTER', Keycode.KEYPAD_ENTER ),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, []),
        (0x000000, None, []),
    ]
}
```

## Safari
```
# MACROPAD Hotkeys: Safari web browser for Mac

from adafruit_hid.keycode import Keycode
from sleep import Sleep

app = {
    'name' : 'MacOS Safari',
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x0A2B5E, '< Back ', [Keycode.COMMAND, '[']),
        (0x0A2B5E, 'Fwd >  ', [Keycode.COMMAND, ']']),
        (0x5E4001, 'Up     ', [Keycode.SHIFT, ' ']  ),
        # 2nd row ----------
        (0x095E06, '< Tab  ', [Keycode.CONTROL, Keycode.SHIFT, Keycode.TAB]),
        (0x095E06, 'Tab >  ', [Keycode.CONTROL, Keycode.TAB]               ),
        (0x5E4001, 'Down   ', ' '),
        # 3rd row ----------
        (0x5E143E, 'Reload ', [Keycode.COMMAND, 'r']),
        (0x5E143E, 'Home   ', [Keycode.COMMAND, 'H']),
        (0x5E143E, 'Private', [Keycode.COMMAND, 'N']),
        # 4th row ----------
        (0x01255E, 'GitHub ', [Keycode.COMMAND, 't', -Keycode.COMMAND,
                           'https://github.com/notifications\n']),
        (0x01255E, 'AWS    ', [Keycode.COMMAND, 't', -Keycode.COMMAND,
                            'http://console.aws.amazon.com\n']),
        (0x01255E, 'Feedly ', [Keycode.COMMAND, 't', -Keycode.COMMAND,
                             'https://feedly.com/\n']),
        # Rotary Encoder ---
        (0x000000, None, Sleep()),
        (0x000000, None, []),
        (0x000000, None, []),
    ]
}
```

## Zoom
```
# MACROPAD Hotkeys: Zoom Hotkeys

from adafruit_hid.keycode import Keycode
from adafruit_hid.consumer_control_code import ConsumerControlCode
from consumer import Toolbar

app = {
    'name' : 'Zoom',
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0x540908, 'Audio  ', [Keycode.COMMAND, Keycode.SHIFT, Keycode.A]),
        (0x544408, 'Screen ', [Keycode.COMMAND, Keycode.SHIFT, Keycode.S]),
        (0x04541B, 'Video  ', [Keycode.COMMAND, Keycode.SHIFT, Keycode.V]),
        # 2nd row ----------
        (0x000754, 'Control', [Keycode.CONTROL, Keycode.OPTION, Keycode.COMMAND, Keycode.H]),
        (0x000000, '       ', []),
        (0x000754, 'Leave  ', [Keycode.COMMAND, Keycode.W]),
        # 3rd row ----------
        (0x000000, '       ', []),
        (0x095E06, 'Play/Pause', [Toolbar(ConsumerControlCode.PLAY_PAUSE)]),
        (0x000000, '       ', []),
        # 4th row ----------
        (0x080F54, 'Vol-   ', [Toolbar(ConsumerControlCode.VOLUME_DECREMENT)]),
        (0x000000, 'VolMute', [Toolbar(ConsumerControlCode.MUTE)]),
        (0x080F54, '  Vol+ ', [Toolbar(ConsumerControlCode.VOLUME_INCREMENT)]),
        # Rotary Encoder ---
        (0x000000, None, [Toolbar(ConsumerControlCode.MUTE)]),
        (0x000000, None, [Toolbar(ConsumerControlCode.VOLUME_DECREMENT)]),
        (0x000000, None, [Toolbar(ConsumerControlCode.VOLUME_INCREMENT)]),
    ]
}
```