## Overview and Setup

To unlock the full capabilities of the badge four challenges must be solved. There is a fifth challenge which offered points for the CTF at the time of the conference but has no bearing on any additional functionality of the ScryptKeeper. The badge has a visual progress indicator by way of the LEDs along the exposed brain. The number of pulsing red diodes will tell you which challenge you are currently on. The badge also has 3 main touch zones which will be used throughout the challenges and especially when unlocked. 

<img src="https://i.imgur.com/4y4Pp02.jpg" width="400" height="500">

To get started you will need a way to read and write serial data. The badge has an obvious USB port to provide the medium for which this serial communication will happen. Once connected to a computer there are multiple ways to establish and read this stream. The easiest solution agnostic of operating system is to leverage a web based app where the browser can handle setting up the USB connection. Many sites like this exist, here is one example: https://webserial.app/ 

Establish a connection to the CircuitPython object after the badge is connected and use a 9600 Baud Rate. You should be able to see text on the output screen. You will use the send box below to supply input to solve each challenge. If you are communicating with the badge in an interactive method like with the screen utility, then unfortunately input is bugged and will not properly display as you type. A tool like webserial.app which breaks out the send feature makes it easier to supply input to the badge

<img src="https://i.imgur.com/D2xD6bx.png" width="600" height="400">

## Challenge 1 

The serial console shows the following on repeat

`[*] Scrypt Locked! Hold Nose to begin activation sequence...`

Holding the nose will suddenly light 2 purple LEDs and provide the following clue

`[+] Sequence Activated! The ScryptKeeper is COUNTING on your demise...`

The ScryptKeeper loves [base 2](https://medium.com/@LindaVivah/learn-how-to-read-binary-in-5-minutes-dac1feb991e)! Using binary we can represent a lot of different values with just 4 lights. With the most significant value starting on the left we can represent 4 bits like so.

<img src="https://i.imgur.com/gePjp9v.jpege" width="500" height="600">

Counting up our values we get 8 + 2 = 10 for the first display of lights. Simply enter this value over the serial stream and another configuration of lights will display. Repeat the process until you unlock the next sequence! 

The values are as follows: 10, 12, 5

Once completed the following flag is displayed: HTH{B1N4RYFLU3NT}. This will only have been useful for CTF points. 

<img src="https://i.imgur.com/JdrtCJ3.png" width="600" height="500">

## Challenge 2

The following string is displayed on repeat. Examining the content should reveal that this is a hexadecimal representation of something. 

`42706d20416b7a677862536d6d786d7a20716120656d697a71766f2069206c71616f6371616d2e204e71766c2062706d20446d766c777a20514c2069766c20587a776c636b6220514c202d205042507b44514c3a58514c7d`

There are many ways to decode this, CyberChef is a great utility for stuff like this.

After it is decoded we get the following scrambled message: 

`Bpm AkzgxbSmmxmz qa emizqvo i lqaocqam. Nqvl bpm Dmvlwz QL ivl Xzwlckb QL - PBP{DQL:XQL}`

As far as cipher's go this one is pretty straightforward. A rotation or Cesaer cipher is at play, meaning each letter has been moved from its true value by some offset. Determining this offset will allow the original message to be recovered. This can be done manually or a tool can be used online to automate this process. Once the shift of 8 has been discovered the original message can be recovered. 

`The ScryptKeeper is wearing a disguise. Find the Vendor ID and Product ID - HTH{VID:PID}`

We must find the VID and PID values of the badge and supply them in the form of HTH{VID:PID} to complete this challenge. There are multiple ways to discover this information based on your operating system. For Windows you can use the Device Manager properties and filter on Hardware IDs. On Linux you can simply use the _lsusb_ utility. If you want to change the identifiers for your badge then you can [update them here](https://github.com/syn-ack-zack/ScryptKeeper/blob/main/ScryptKeeper/Firmware/src-circuitpython-fork/ports/atmel-samd/boards/qtpy_m0_haxpress/mpconfigboard.mk) and rebuild a new UF2 firmware image. This lets you spoof whatever device you choose.

<img src="https://i.imgur.com/ETIKhvS.png" width="600" height="50">
<br>
<img src="https://i.imgur.com/In0blPq.png" width="500" height="600">


Holding the nose will pause the LED animation and await for user input. Supplying the following flag will unlock the next challenge.
 
`HTH{045E:001B}`

## Challenge 3

The following message is sent on repeat. 

`[!] The ScryptKeeper is dying to tell you a secret...Hold his Mouth to let him speak...`
<br>
`[*] Hold Nose to enter flag`

Holding a finger on the mouth of the ScryptKeeper will cause the LEDs to turn blue and the mouse to move sporadically. It seems a message is trying to be sent to us, perhaps if we provide a pad for the ScryptKeeper to write... Using your favorite drawing app place the cursor in the middle and hold the mouth, you should now see dots and dashes when zoomed in. The next step is to decode the Morse. 

<img src="https://i.imgur.com/ZPG7ob8.png" width="800" height="600">

When decoded the message should read _HTH{S3ANC3SIGNAL}_ however there exists a typo in the conference day code where the last two letters 'A' and 'L' are written flipped in the Morse message. **You will need to flip these letters so it spells the word SIGNAL.**

Holding the nose will allow for the flag to be submitted unlocking the next challenge!

## Challenge 4

The fourth and final challenge before unlocking the badge starts with the following clue on repeat. 

`[*] You ART not going to believe where the ScryptKeeper hid this one...`
<br>
`[+] Transmitting!`

The clue here is You Art = UART. UART is a common and simple serial protocol for data transfer involving a TX and RX line. This challenge is a little more hardware based and is going to require the use of some additional tools. An [FTDI USB to Serial Adapter](https://www.amazon.com/HiLetgo-FT232RL-Converter-Adapter-Breakout/dp/B00IJXZQ7C/ref=sr_1_7?keywords=ftdi+usb+to&qid=1638505504&sr=8-7) is useful for inspecting UART TX/RX channels, you can also [repurpose an old Arduino](https://create.arduino.cc/projecthub/PatelDarshil/ways-to-use-arduino-as-usb-to-ttl-converter-475533) to do the same.

Once you have your hands on some hardware hacking tools to inspect UART traffic the next step is to identify the RX and TX pins. You can reference the chip markings as an ATSAMD21E microcontroller and reference the pinout in the specification documents in attempts to try to follow the traces to each pair of breakout pins to identify RX/TX. Or simply try each pair until we can read some data. The bottom left pair of pins are the desired UART connection points. After connecting jumper wires to the RX/TX pins the same process to communicate with the badge over serial can be done with the FTDI adapter / Arduino to read the UART stream. Simply connect to the device in your preferred app except set your Baud Rate to 115200 for better results here. 

<img src="https://i.imgur.com/DhFYLsn.jpeg" width="600" height="500">

If all goes well you should see a challenge flag beaconing out over this hidden serial channel. Hold the nose to enter this final flag and unlock your badge! 

`HTH{3n73rTh3SCRYPT}`

<img src="https://i.imgur.com/ipsUyQM.png" width="600" height="500">

Congrats! Reboot your badge to see that your filesystem is now unlocked and your badge state is brand new. Fancy bling modes, a mouse jiggler, and a rubber ducky platform are now available to you. 

<img src="https://i.imgur.com/HPZaIBx.png" width="900" height="300">


## Challenge 5 (Points Only)

Once the filesystem is unlocked an image can be viewed within here (scryptkeeper.png) that seems out of place. The last challenge involves steganography. Using the least significant bit technique a secondary image was hidden within the pixel data of this image. 

<img src="https://i.imgur.com/puQRHBe.png" width="600" height="400">

Using an available tool can help assist with the recovery: https://github.com/RobinDavid/LSB-Steganography

<img src="https://i.imgur.com/Ii3bfoB.png" width="600" height="400">


## Cheat Code (Safe Mode)

Is your badge locked but can't bother with all that nonsense. CircuitPython will skip our boot code if a RESET is triggered during initial boot. If you watch the right eye it will flash yellow for a second or two, a RESET must be triggered during this time. A RESET pad is exposed near the lanyard hole on the back of the badge. Shorting this pad to a ground will trigger a reset. Once a reset is triggered, tap the pad again while the eye is still flashing yellow to boot into safe mode. 

Here's more information from Adafruit about Safe Mode 

https://learn.adafruit.com/welcome-to-circuitpython/troubleshooting

This image shows the RESET pad and the closest ground pin. Using a wire to connect those two momentarily will act as a RESET button press. 

<img src="https://i.imgur.com/kgHe3he.jpg" width="600" height="400">

If you are successful you should see a drive mounted called SCRYPTKEEPR, go into here a change the _state_ file to the value of 5. This will indicate a fully unlocked badge without doing all the work :)


