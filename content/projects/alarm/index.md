---
title: "Alarm"
date: 2025-04-14T21:14:23+02:00
draft: false
---

I created an Alarm that listens to MQTT messages. I picked the alarm up in Japan, it uses PWM and a 12 volt input to work. I wanted to use an ESP32 with this project which in hindsight was not the best move per se. To switch the alarm on and off I used a MOSFET (IRLZ44N) which worked quite well. The power is supplied by a 2 amp 12 volt power supply, maybe a usb-C PD board could have been more beautiful to integrate. The ESP32 also gets its power from this 12 volt power supply, only through a 5 volt buck converter. I deemed this to be a bit more safer than just jamming the 12 volt in the esp even though I read this could be possible on some boards. It's got an on off switch on both sides; one for the whole alarm, the other for just the alarm light. The temperature and the message type & alarm message string is displayed on the screen. The case was made in FreeCAD using a parametric design. To reduce wear and tear on the gears of the alarm, it now slowly speeds up and down. 

## future work
I want to use it now in my home, the firmware is really annoying to get right. After a new Linux install I found that some libraries changed a bit. I want to use ESP-HOME for a smoother experience also with home assistant.

{{< gallery >}}
  <img src="alarm0.jpg" class="grid-w33" />
  <img src="alarm1.jpg" class="grid-w33" />
  <img src="alarm2.jpg" class="grid-w33" />
  <img src="alarm3.jpeg" class="grid-w33" />
{{< /gallery >}}