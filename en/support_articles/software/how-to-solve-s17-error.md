# How to solve S17 error?


S17: Single-turn Encoder Error

Product: xArm series, UF 850, Lite6

UFactory version: V2.4.0+



## Status code=16

### Choose a solution
Please confirm your robot model and joint firmware version first, then select a solution according to the table below.

| Robot Model | Joint Firmware | Solution |
| ----------------------- | -------- | -------- |
| xArm 1303 or lower version | Not required | Solution 1 |
| xArm 1304 or Lite6 | < 4.0.18 | Solution 1 |
| xArm 1304 or Lite6 | ≥ 4.0.18 | Solution 2 |
| xArm 1305 or UF850 | Not required | Solution 2 |

[How to check the joint firmware? | UFactory Docs](https://docs.supportarticle.ufactory.cc/support_articles/hardware/how-to-update-the-joint-firmware.html)

### Solution 1

Code:S17  , Joint ID: \*(can be 1\~7)   , status code:16.

1. press down the E-stop button and then release.
2. Do not enable the robot. Enter 'Settings-General-Debugging Tools-Joing', send `H101 D0104 V1 I*` to unlock joint\*, manually move joint\* a little bit (Note: For Lite6, it is recommended to rotate joints 4, 5, or 6 by at least 45°), and then send `H101D0813V2I*` , press down E-stop button. (This step will reset the zero position, so you need to mark the zero position of joint\* before moving)
3. release the E-stop button, move Joint\* to the zero position, send `D13 I*` , press down E-stop button.
4. release the E-stop button, try to enable the robot again.

### Solution 2

Code:S17  , Joint ID: \*(can be 1\~7)   , status code:16.

1. press down the E-stop button and then release.
2. Download and launch [xarm-tool-gui](https://drive.google.com/drive/folders/19qFJlldeSs_SH1UTjnMnNToeXC-BqS-N?usp=sharing), Enter the controller IP address and click Connect.
3. Switch to the ApiTool tab, select the faulty Joint ID, and click Clear Single-turn Status Code 16.
4. Press the Emergency Stop (E-Stop) button, wait for 5 seconds, then release it. Try to enable the robotic arm again.

![](../assets/S17.png)

