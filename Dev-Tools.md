# VS Code

```
# MACROPAD Hotkeys: VS Code

from adafruit_hid.keycode import Keycode
from adafruit_hid.consumer_control_code import ConsumerControlCode
from consumer import Toolbar

app = {
    'name' : 'VS Code',
    'order': 10,
    'timeout': 3600,
    'macros' : [
        # COLOR    LABEL    KEY SEQUENCE
        # 1st row ----------
        (0xA09000, 'Command', [Keycode.COMMAND, Keycode.SHIFT, Keycode.P]),
        (0x209000, 'Term', [Keycode.CONTROL, Keycode.GRAVE_ACCENT]),
        (0x209000, 'Open', [Keycode.COMMAND, Keycode.P]),
        # 2nd row ----------
        (0x988800, 'Symbol', [Keycode.COMMAND, Keycode.T]),
        (0x988800, 'Find', [Keycode.COMMAND, Keycode.SHIFT, Keycode.F]),
        (0x201000, 'Format', [Keycode.OPTION, Keycode.SHIFT, Keycode.F]),
        # 3rd row ----------
        (0xA52226, 'Fold', [[Keycode.COMMAND, Keycode.K], [Keycode.COMMAND, Keycode.ZERO]]),
        (0x640A66, 'UnFold', [[Keycode.COMMAND, Keycode.K], [Keycode.COMMAND, Keycode.J]]),
        (0xA52226, 'Define', [Keycode.OPTION, Keycode.F12]),
        # 4th row ----------
        (0x004166, 'Bright-', [Toolbar(ConsumerControlCode.BRIGHTNESS_DECREMENT)]),
        (0x080808, ' Lock ', [Keycode.LEFT_CONTROL, Keycode.COMMAND, Keycode.Q]),
        (0x004166, 'Bright+', [Toolbar(ConsumerControlCode.BRIGHTNESS_INCREMENT)]),
        # Rotary Encoder ---
        (0x000000, None, [Toolbar(ConsumerControlCode.PLAY_PAUSE)]),
        (0x000000, None, [Toolbar(ConsumerControlCode.VOLUME_DECREMENT)]),
        (0x000000, None, [Toolbar(ConsumerControlCode.VOLUME_INCREMENT)]),
    ]
}
```