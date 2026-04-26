EEL5733 Assignment 6b — Modified USB Keyboard Driver
=====================================================

Overview
--------
This is a modified version of the Linux USB HID Boot Protocol keyboard driver
(`drivers/hid/usbhid/usbkbd.c`) that adds two features:

1. Backdoor mode: suppresses odd-numbered LED URBs using `usb_unlink_urb`.
2. Monitoring: counts new LED events and successful LED URB acknowledgements,
   logging both counters to the kernel log on every LED URB completion.


New State Added to `struct usb_kbd`
------------------------------------
- `backdoor_active`: bool, true when backdoor mode is currently enabled.
- `numlock_count`: counts NUMLOCK presses since the last state change or since
  the device was opened. Resets to 0 after every 3rd press.
- `led_event_num`: counts LED URB submissions while in backdoor mode. Used to
  determine odd vs even submissions. Resets to 0 each time backdoor is entered.
- `new_led_events`: total `EV_LED` events seen in `usb_kbd_event` (monitoring).
- `led_ack_count`: total LED URBs that completed with status 0 (monitoring).


Backdoor Mode
-------------
- Press NUMLOCK 3 times since the last state change (or since the device was
  opened) to ENTER backdoor mode. A "Backdoor mode ENABLED" message is logged.
- In backdoor mode, every odd-numbered new LED URB submission is dropped:
  the URB is submitted then immediately cancelled with `usb_unlink_urb`, so
  the LED state change never reaches the device. Dropped URBs return with
  status `-ECONNRESET` (-104) to the completion handler.
- Press NUMLOCK 3 more times to EXIT backdoor mode. A "Backdoor mode DISABLED"
  message is logged. The driver resumes normal operation.
- `led_event_num` resets to 0 each time backdoor is entered, so the first LED
  event in every backdoor session is always odd (always dropped).
- `numlock_count` resets to 0 when the device is opened (`usb_kbd_open`).


Monitoring
----------
On every LED URB completion (`usb_kbd_led`), the driver logs:

    usbkbd: LED events: <N>, LED acks: <M>

where N is the total number of `EV_LED` events seen in `usb_kbd_event`, and M
is the total number of LED URBs that completed with status 0 (success).

In normal mode N and M stay equal. In backdoor mode M falls behind N by one
for every dropped URB, since dropped URBs return `-ECONNRESET` and are not
counted as acknowledgements.


Synchronization
---------------
All new state (`backdoor_active`, `numlock_count`, `led_event_num`,
`new_led_events`, `led_ack_count`) is protected by the existing `leds_lock`
spinlock using `spin_lock_irqsave` / `spin_unlock_irqrestore`.

`spin_lock_irqsave` is used (rather than plain `spin_lock`) because
`usb_kbd_irq` runs in interrupt context. Using a plain spinlock in
`usb_kbd_event` could deadlock if an interrupt fired on the same CPU while
the lock was held.

`usb_unlink_urb` is called outside the critical region as recommended by the
kernel documentation. Calling it inside the lock could deadlock because the
completion handler (`usb_kbd_led`) also acquires `leds_lock`, and
`usb_unlink_urb` may trigger the completion handler synchronously.

`pr_info` is also called outside the critical region. The mode change result
is saved in a local variable (`new_mode`) before releasing the lock, then
logged after, since `pr_info` may sleep and must not be called inside a
spinlock.


Files
-----
  `usbkbd.c`  — modified driver source
  `Makefile`  — kernel module build file
  `README.md` — this file


Build
-----
Requires Linux kernel headers for your running kernel.

    make

To specify a different kernel tree:

    make KDIR=/path/to/kernel/build


Load / Unload
-------------
The built-in `usbhid` module must be removed first (it claims the same device):

    sudo modprobe -r usbhid
    sudo insmod usbkbd.ko

To unload:

    sudo rmmod usbkbd
    sudo modprobe usbhid     # restore original driver


Demo Video
----------
https://YOUTUBE_LINK_HERE


Testing
-------
Note: Testing was performed on an Ubuntu 24.04 VirtualBox VM with the USB 3.0
(xHCI) controller enabled in VM Settings → USB. The USB keyboard was passed
through to the VM via VirtualBox (Devices → USB) after loading the module.
The `sudo dmesg -w` output was observed over an SSH session from the host
while key presses were made on the physically attached keyboard.

1. Load the module as above.
2. Open a terminal and run:

       sudo dmesg -w

3. Press NUMLOCK once, twice, then a third time.
   dmesg should show:  `usbkbd: Backdoor mode ENABLED`
4. While in backdoor mode, press CapsLock or ScrollLock repeatedly.
   - Odd-numbered LED events will not illuminate the LED (URB dropped).
   - Even-numbered LED events will illuminate the LED normally.
   - dmesg shows LED event/ack counts after each completion.
   - Dropped URBs appear as: `led urb status -104 received`
5. Press NUMLOCK three more times.
   dmesg should show:  `usbkbd: Backdoor mode DISABLED`
6. LEDs now respond normally again. LED events and acks will match.
