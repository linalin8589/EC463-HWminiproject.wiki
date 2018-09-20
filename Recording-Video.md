**Initial Attempts**

We were able to successfully stream live video as shown in the photo below. ![](https://github.com/linalin8589/EC463-HWminiproject/blob/master/Capture%20of%20Live%20Video%20Streaming.jpg)

We were also able to record a short video using the `raspivid -o videoname.h264` command and we used to `MP4Box -add videoname.h264 videoname.mp4` to make it easily downlable from our repo and playable. The original video is included in our repo under "cars_rec.h254" and the .mp4 version is included under "cars_rec.mp4" in our repo.


**Unfortunately...**

The connection between our Pi and camera failed before we were able to use to obtain a recording of cars and process the recording with our car detection program. We tried various solutions including double checking that the physical connection between the Pi and camera, confirming that our camera module was enabled, and updating the Pi's firmware and rebooting. However, none of these solved our connection issue. Below (cam_rec.py in our repo) is the python script we would have used to record and save a video.

```from picamera import PiCamera
from time import sleep

camera = PiCamera()

camera.start_preview()
camera.start_recording('/home/pi/cam_rec.h264')
sleep(30)
camera.stop_recording()
camera.stop_preview()