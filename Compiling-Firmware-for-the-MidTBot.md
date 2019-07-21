The ESP32 version of the MidTBot uses [Grbl_ESP32](https://github.com/bdring/Grbl_Esp32) firmware.

You only need to change one line in the firmware to tell it you are using the MidTBot. In config.h change the line with ...

#define CPU_MAP_ESP32

to...

#define CPU_MAP_MIDTBOT // these are defined in cpu_map.h

Follow the [compile instructions](https://github.com/bdring/Grbl_Esp32/wiki/Compiling-the-firmware).