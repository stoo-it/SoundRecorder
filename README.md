# SoundRecorder
## Creating a sound recorder from a Raspberry Pi (or similar).
### Why do it?
I remember being on a movie set, seeing the Boom Operator hauling around a massive Tascam recorder. I thought, surely there's better ways to do that?

### What you need (or at least, what I used)
#### A Raspberry Pi or similar single-board computer
I used a Raspberry Pi One B+, so you definitely don't need anything powerful. You will, however, need at least three USB sockets so this may limit your choices (or require a hub).
#### A portable charger or power bank
You need to power the device and be on-the-move too. It must provide 5 volts at a high-enough current to power the computer and any USB devices. In my case, that means a minimum of 2 Amps, preferably 2.5 Amps or more.
#### A video screen of some kind
You need to see what you're doing. I use a Waveshare TFT32, which is a 3.2-inch resistive touchscreen designed to fit perfectly on top of the Raspberry Pi. It connects to the GPIO pins (but you could probably use something connected to the HDMI port if you had to - the touchscreen is not necessary).
The Waveshare TFT32 has one other advantage - it has three tactile switches built-in. I decided to use these to control the sound recorder. If you don't have any switches on yours, you can always change my code to use a keyboard.
#### A microphone that you can connect to USB socket
I use a Blue Yeti, but any good microphone with USB output will work. If you want to use a mic with a standard 3.5mm audio jack, you'll need some way to convert the output to USB. I've used a Soundblaster Play USB card to do this, and it worked great.
#### A small USB flash drive
You don't want to store the sound files on the main SD card, because you'll wear it out. You want to store them on something portable, so when you turn off your sound recorder you can just pull the flash drive out and transfer the files to another computer.
#### A portable keyboard with USB dongle
You still need to be able to interact with the computer, so you'll need a keyboard. I used the smallest wireless keyboard I could find.
#### Optional: wi-fi dongle
The Raspberry Pi One B+ has neither a built-in wifi connection or an onboard clock. I had to put a wifi dongle in the last remaining USB socket. Every morning before leaving home, I would quickly turn on the Raspberry Pi and connect to my wifi so the Pi would set its clock to network date & time. Since the sound files are datestamped and timestamped, I thought it necessary to at least have the correct date.
If your computer has built-in wifi or a built-in battery-backed clock, you won't need the wi-fi dongle.

### Code to follow in next couple of weeks
#### Dependencies: alsa-utils
