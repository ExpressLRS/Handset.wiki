## Increased Internal Gimbal Resolution

https://github.com/ExpressLRS/Handset/pull/17 increased the resolution that the ADC data is stored at from 12 to 13 bits, which allows full resolution after scaling at up to 12 bits over the air. After picking up this change you will need to re-calibrate the sticks (recommended) or if you want a quick fix, just multiply the existing calibration values by 2.