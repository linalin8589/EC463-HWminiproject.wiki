**Connecting the Pi NoIR Camera to the Pi Zero**

Using the camera cable provided with the Pi NoIR Camera, we were able to physically connect the camera to the Pi.

**Configuring the Camera Module**

As per Professor Hirsch's instructions, we added `bcm2835-v4l2` to /etc/modules to access our camera. Once doing this, we used `sudo raspi-config` to make sure that our camera module was enabled therefore making our camera accessible.