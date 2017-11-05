Welcome to the BeagleBone-GPIO wiki!

I am using BeagleBone Black and Kernel 4.4.30-ti-r64

If the pin mux setting of the pin is > 0x07 you can use the pin directly.

How to check :  **cat /sys/kernel/debug/pinctrl/44e10800.pinmux/pins**

If the pin mux setting is different you need to change the device tree.

I tried to use cape manager but without success.

Finally this worked for me:



