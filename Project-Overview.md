### Overview

This project will extend our aesdchar driver to provide hardware-based visualization and control.

The driver will display the state of the circular buffer on an array of LEDs. Each entry will have a green and red LED. Visualization will be as described below:
- Command unfilled - no light
- Command "small" (less than 30 characters) - green light
- Command "large" (greater than or equal to 30 characters) - red light

LED states will be controlled directly by the driver via kernel mechanisms provided in linux/gpio.h

Additionally, a pushbutton will trigger a kernel interrupt handler which clears out our aesdchar buffer, also updating our LED visualization to reflect this.

Finally, a shell script will be written to automate the filling of our driver with different strings and perform a "light show."

### Goals/Motivation
- Explore LDD3 chapter 10 in kernel interrupt handling via pushbutton
- Provide a fun visualization of our aesdchar device driver
- Explore interaction with hardware from within device drivers, and further explore the kernel's GPIO code
- Build a custom Linux image and device driver for the Raspberry Pi via buildroot
- Expand on previous char device driver we developed
- Learn about additional driver debug techniques

### Block Diagram
![final_proj_aesd](https://github.com/cu-ecen-aeld/final-project-betai97/assets/22510384/9794ec2f-1534-492b-889d-3ae6cd6c2efe)

### Target Build System
Buildroot will be used as the build system in this project.
 
### Hardware Platform
- 1x Raspberry Pi 3 Model B+
- 10x Green LEDs
- 10x Red LEDs
- 20x 100 ohm resistors
- 1x breadboard for circuit
- 1x pushbutton

### Open Source Projects Used
- Buildroot: https://buildroot.org/
- Linux kernel: https://github.com/torvalds/linux
- As a reference, Embetronicx has good examples of device driver development with GPIO: https://github.com/Embetronicx/Tutorials/tree/master/Linux/Device_Driver/

### Previously Discussed Content
- char driver development
- buildroot (on qemu)

### New Content
- Invoking hardware and GPIO from within kernel module
- Using kernel interrupts to interact with our driver
- buildroot (on hardware)
- driver debug techniques on hardware

### Shared Material
N/A

### Source Code Organization
- Buildroot setup will be hosted on my final project repo: https://github.com/cu-ecen-aeld/final-project-betai97
- char driver source will continue to be hosted on my assignments 3 & later repo: https://github.com/cu-ecen-aeld/assignments-3-and-later-betai97
 
### Team Project Members
- Just me

### Schedule Page
[Sprints Schedule](https://github.com/users/betai97/projects/1/views/1?groupedBy%5BcolumnId%5D=64661701)

### Conclusion / Final Thoughts

#### Results
- Ended up reducing cbuf size. Made breadboarding less of a mess
- Tags of code here
    - Created tag for assignments 3 repo w/ driver code: https://github.com/cu-ecen-aeld/assignments-3-and-later-betai97/releases/tag/final-project-complete
    - Created tag for final-project repo w/ buildroot code: https://github.com/cu-ecen-aeld/final-project-betai97/releases/tag/final-project-complete
        - Contains defconfig / menuconfig modifications to build targeting the Raspberry Pi
        - Contains rootfs overlay with my light show script
- Was able to operate driver as discussed in project overview, after a bunch of debugging effort

#### Thoughts / Learnings
- Developing for Sofware/Hardware at the same time is hard
  - Hardware is hard
    - My Rpi was rebooting when i hit my pushbutton
    - I spent forever examining my code, looking for an invalid memory access
    - Ended up being a basic wiring problem to my 4 pin pushbutton was wrong, I had a short
  - Sofware / drivers are hard (though a little less than hw, since you have dmesg & friends)
    - None of my LEDs were lighting up
    - Spent a while investigating my circuit. Thought maybe Rpi couldn't source enough power or i had a wiring issue
    - With prints and dmesg, diagnosed it to a basic logic issue
- On IRQs - pay attention to rising/falling edge, level trigger type
  - I spent a while trying to figure out why my interrupt wasn't being triggered. Had the wrong trigger type set
- Know your hardware / board
  - For the longest time, my Rpi rainbow-screened. Had no clue why
  - Browsed around online for a long time, looking for potential culprits
  - Tried different power source, unplugging all peripherals / gpio, different SD card
  - Ultimately - issue turned out to be my Rpi is a B+, not a 3B+... basic/embarrassing mistake, but cost me some time
- Be careful when flashing SD card
  - I accidentally over-wrote a couple USB drives