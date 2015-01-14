```bash
$ cat /sys/class/sound/card0/id 
PCH

cat /sys/class/sound/card0/number 
0

$ cat /sys/class/sound/card0/hw*/chip_name 
VT2020
PantherPoint HDMI

$ cat /sys/class/sound/card0/hw*/vendor_name
VIA
Intel

$ cat /sys/class/sound/card0/hw*/modelname
<empty>

$ cat /proc/asound/pcm
00-00: VT2020 Analog : VT2020 Analog : playback 1 : capture 1
00-01: VT2020 Digital : VT2020 Digital : playback 1
00-02: VT2020 Alt Analog : VT2020 Alt Analog : playback 1 : capture 1
00-03: HDMI 0 : HDMI 0 : playback 1
01-00: USB Audio : USB Audio : capture 1
```