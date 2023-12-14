## Overview
This page provides an overview of Ben's contribution to his AESD Final Project

## Video Outline
See [my project video](https://drive.google.com/file/d/1W-2muZbH1qPiMpTBG496MuBJDtJAyaQ8/view?usp=sharing)

The video demonstrates:
* A write of a string smaller than 20 characters to driver, lighting up the circular buffer first entry LED green
* Second one larger than 20 characters, lighting up red
* A third write, and then a fourth one wrapping around the 3-item large circular buffer, over-writing the first entry and demonstrating such on the LED array
* cat command showing circular buffer content
* Press of pushbutton activating kernel driver interrupt, clearing circular buffer state and showing LEDs reflect updated empty state
* cat command again, showing now empty circular buffer content
* Light show demo script

## Challenges

My most difficult challenges when implementing this project were:
1. For the longest time, my Rpi rainbow-screened. Had no clue why
1. My Rpi was rebooting when i hit my pushbutton
1. Later - I spent a while trying to figure out why my interrupt wasn't even being triggered
1. None of my LEDs were lighting up at first
1. I accidentally over-wrote a couple USB drives when trying to image my Pi's SD card

## Lessons Learned (Numbered bullets correspond to each challenge)
The most important topics I learned from this project were:
1. Know your hardware / board
    - *For the longest time, my Rpi rainbow-screened. Had no clue why*
    - Browsed around online for a long time, looking for potential culprits
    - Tried different power source, unplugging all peripherals / gpio, different SD card
    - Ultimately - issue turned out to be my Rpi is a B+, not a 3B+... basic/embarrassing mistake, but cost me some time
2. Hardware is hard
    - *My Rpi was rebooting when i hit my pushbutton*
    - I spent forever examining my code, looking for an invalid memory access
    - Ended up being a basic wiring problem to my 4 pin pushbutton was wrong, I had a short
3. On IRQs - pay attention to rising/falling edge, level trigger type
    - *I spent a while trying to figure out why my interrupt wasn't being triggered. Had the wrong trigger type set*
4. Sofware / drivers are hard (though a little less than hw, since you have dmesg & friends)
    - *None of my LEDs were lighting up*
    - Spent a while investigating my circuit. Thought maybe Rpi couldn't source enough power or i had a wiring issue
    - With prints and dmesg, diagnosed it to a basic logic issue
5. Be careful when flashing SD card
    - *I accidentally over-wrote a couple USB drives*