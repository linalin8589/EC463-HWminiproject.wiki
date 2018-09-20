**Installing the Operating System for the Pi**

We purchased a 16GB SDCard and installed Raspian onto it. Due to the short time available, we opted to install Raspian using NOOBS. The "New Out Of Box Software" made setting up the Raspberry Pi much easier. Moreover, we did not need to download any special imaging software and had a recovery interface which gave us a safety layer if anything goes wrong. Instructions on how to install NOOBS: https://www.raspberrypi.org/documentation/installation/noobs.md

**Connecting to the Pi**

Following the instructions given by Professor Hirsch on GitHub, we connected the Raspberry Pi to the internet via wifi (BU's 802.1x). To prevent outside users from accessing our Pi, we changed the default password to a more secure one. With the Raspberry Pi on the BU Wifi, we could easily ssh into the Raspberry Pi. This allowed us to work without using any monitor. We have also installed screen, which allowed us to build on the Raspberry Pi without having to leave the ssh session open.

**Installing OpenCV**

We decided to use OpenCV as the computer vision and machine learning software library. Our main reason behind choosing OpenCV was because it is open-source and has been used extensively by many people. This meant that problems we would run into would easily have an online solution. Moreover, given our non-computer engineering background, OpenCC was the easiest to install with multiple tutorials on how to. We followed: https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/. The tutorials were helpful and well-documented. However, the build time took over 24 hours on the Pi. We would reconsider cross compiling OpenCV on a computer for a Raspberry Pi, as it may take drastically take less time to build.