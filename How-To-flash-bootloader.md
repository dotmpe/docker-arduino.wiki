### USBasp
The USBasp driver does not have a dedicated device, it accesses
``/dev/bus`` first (and then ``/proc/bus`` and ``/dev``) as
a `strace` shows.

This is the output after plugged in:
```
$ sudo dmesg | grep usb
[...]
[ 7011.269303] usb 3-2.1: new low-speed USB device number 16 using ohci-pci
[ 7011.390523] usb 3-2.1: New USB device found, idVendor=16c0, idProduct=05dc
[ 7011.390529] usb 3-2.1: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 7011.390532] usb 3-2.1: Product: USBasp
[ 7011.390534] usb 3-2.1: Manufacturer: www.fischl.de

$ sudo lsusb | grep 05dc
Bus 003 Device 016: ID 16c0:05dc Van Ooijen Technische Informatica shared ID for use with libusb

$ ls -la /dev/bus/usb/003/016 
crw-rw-r-- 1 root root 189, 271 Dec 14 22:13 /dev/bus/usb/003/016
```

That USB-bus device has to be shared with the docker container, and be
writable. The docker arduino user is in group dialout, which matches the
group dialout on my docker host. So I run the following after plugging the
USBasp in:
```
find /dev/bus/usb/ -not -type d |
  while read dev; do sudo chgrp dialout "$dev"; done
```

After that, the bootloader can be flashed using `avrdude`, using ``arduino-run``
to start the container. Gleaning the fuse settings and bootloader file from
``boards.txt``:
```
$ find ~/.arduino15 -iname boards.txt
/home/arduino/.arduino15/packages/arduino/hardware/avr/1.8.2/boards.txt
$ grep 'uno\..*bootloader' ~/.arduino15/packages/arduino/hardware/avr/1.8.2/boards.txt
[see fuses/bootloader file]
$ cd ~/.arduino15/packages/arduino/tools/avrdude/6.3.0-arduino17/ && ./bin/avrdude -p m328p -C etc/avrdude.conf -c usbasp -e -U lock:w:0x3F:m -U lfuse:w:0xFF:m -U hfuse:w:0xDE:m -U efuse:w:0xFD:m -U flash:w:/home/arduino/.arduino15/packages/arduino/hardware/avr/1.8.2/bootloaders/optiboot/optiboot_atmega328.hex -U lock:w:0x0F:m
```
Adjust to the board and firmware that applies in your case.

To decode fuses for AVR use Frank Zhao's [AVR Fuse Calculator](http://eleccelerator.com/fusecalc/fusecalc.php?chip=atmega328p).
Also, in case of the Atmega328P, note that some arduino board settings reserve
too much for the optiboot bootloader, using the same fuses as for the older
``ATmegaBOOT_168_atmega328.hex``. [Arduino Nano ATmega328P bootloader difference](https://arduino.stackexchange.com/questions/51866/arduino-nano-atmega328p-bootloader-difference)
