# How to solve C60 error?

C60: Linear speed exceeds limit in ServoJ mode.

Product: xArm series, UF850, Lite6

Firmware: V2.3.0+

UFactory Studio: V2.3.0+

For safety reasons, a TCP speed limit is applied even for joint motion in ServoJ mode:

| Robot Model | Base Speed |
| --- | --- |
| xArm series / UF850 | 1000mm/s |
| Lite6 | 500mm/s |

Actual speed limit = speed factor (default 1.2) × base speed, i.e. **1200mm/s** by default for the xArm series / UF850 and **600mm/s** by default for Lite6.

When the arm works at extended reach, the TCP speed can easily exceed the threshold, which triggers the C60 error.

## Solution

1. Check the current motion path and speed settings. Try to reduce the motion speed, or avoid moving at high speed when the arm is at extended reach.
2. If a higher speed limit is really required for your application, adjust the speed factor via `set_linear_spd_limit_factor` and call `save_conf` to save the setting.

> **Note**
>
> Increasing the speed factor will increase the actual running speed of the robot and may bring safety risks. Please modify it carefully after a safety evaluation.

### Example Code

```python
import time
from xarm.wrapper import XArmAPI

arm = XArmAPI('192.168.1.xxx')  # controller IP

arm.set_mode(1)
arm.set_state(0)
time.sleep(0.5)

# Set the speed factor, e.g. to 1.5 (default is 1.2)
code = arm.set_linear_spd_limit_factor(1.5)
print(code)

# Save the setting
arm.save_conf()

# Get the current speed factor
code, factor = arm.get_linear_spd_limit_factor()
print(code, factor)
```

For full parameter and return value descriptions, see [xArm-Python-SDK](https://github.com/xArm-Developer/xArm-Python-SDK/blob/master/doc/api/xarm_api.md).
