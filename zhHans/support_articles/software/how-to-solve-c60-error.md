# 如何解决C60错误

C60：关节伺服模式线速度超出限制

适用产品：xArm 系列、UF850、Lite6

适用固件版本：V2.3.0+

适用studio版本：V2.3.0+

出于安全考虑，即使在 ServoJ 模式下进行关节运动，我们也会对 TCP 速度设置限制：

| 机械臂型号 | 基准速度 |
| --- | --- |
| xArm 系列 / UF850 | 1000mm/s |
| Lite6 | 500mm/s |

实际速度限制 = 速度倍数（默认 1.2）× 基准速度，即 xArm 系列 / UF850 默认为 **1200mm/s**，Lite6 默认为 **600mm/s**。

当手臂伸展工作时，TCP 速度极易超过阈值，从而触发 C60 错误。

## 解决方法

1. 检查当前的运动轨迹与速度设置，尝试降低运动速度，或避免手臂在大伸展状态下高速运动。
2. 若确认应用场景确实需要更高的速度上限，可通过 `set_linear_spd_limit_factor` 调整速度倍数，并调用 `save_conf` 保存设置。

> **注意**
> 
> 调高速度倍数会增加机械臂的实际运行速度，可能带来安全风险，请在完成安全评估后谨慎修改。

### 示例代码

```python
import time
from xarm.wrapper import XArmAPI

arm = XArmAPI('192.168.1.xxx')  # 控制器IP

arm.set_mode(1)
arm.set_state(0)
time.sleep(0.5)

# 设置速度倍数，例如改为 1.5，默认值为 1.2
code = arm.set_linear_spd_limit_factor(1.5)
print(code)

# 保存设置
arm.save_conf()

# 查看当前速度倍数
code, factor = arm.get_linear_spd_limit_factor()
print(code, factor)
```

完整的参数与返回值说明见 [xArm-Python-SDK](https://github.com/xArm-Developer/xArm-Python-SDK/blob/master/doc/api/xarm_api.md)。
