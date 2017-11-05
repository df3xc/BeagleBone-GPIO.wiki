Welcome to the BeagleBone-GPIO wiki!

I am using BeagleBone Black and Kernel 4.4.30-ti-r64

If the pin mux setting of the pin is > 0x07 you can use the pin directly.

How to check :  **cat /sys/kernel/debug/pinctrl/44e10800.pinmux/pins**

If the pin mux setting is different you need to change the device tree.

I tried to use cape manager but without success.

Finally this worked for me:


# Install DTB-REBUILDER

cd /home/debian
git clone https://github.com/RobertCNelson/dtb-rebuilder.git

cd dtb-rebuilder/

./dtc-overlay.sh

# Change a DTS source file

cd src/arm

Change MDIO and MDC as GPIO pins

nano am335x-bone-common.dtsi


# After changing a DTS / DTSI file

 make clean

 make all

 make install


# Apply anf verify changes

Reboot

export PINS=/sys/kernel/debug/pinctrl/44e10800.pinmux/pins

cat $PINS | grep 94







