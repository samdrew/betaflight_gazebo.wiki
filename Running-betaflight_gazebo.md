The final stage is integrating the code in this repository with the remainder of the infrastructure.

This is effectively a matter of starting the components one-by-one and ensuring they all connect correctly. When this occurs the controller the input to the simulation, and allow flight with a first-person view. Each component will be required to open in a separate terminal window. 

## Step 1 - Start Gazebo

In a terminal window with access to the UI, run:

```
gz sim -v 4 iris_runway_betaflight.sdf
```

The `-v 4` sets console logging to full, while the `iris_runway_betaflight.sdf` should be loaded from the configuration of the `GZ_SIM_RESOURCE_PATH` environment variable. 

Once the UI has loaded press Play (▶️) in the bottom-left of the display to start the simulation.

## Step 2 - Start Betaflight SITL

```
cd betaflight
./obj/main/betaflight_SITL.elf
```

This will load with the statements:

```
[SITL] The SITL will output to IP 127.0.0.1:9002 (Gazebo) and 127.0.0.1:9001 (RealFlightBridge)
[system]Init...
[SITL] init PwmOut UDP link to gazebo 127.0.0.1:9002...0
[SITL] init PwmOut UDP link to RF9 127.0.0.1:9001...0
[SITL] start UDP server @9003...0
[SITL] start UDP server for RC input @9004...0
[FLASH_Unlock] loaded 'eeprom.bin', size = 32768 / 32768
[timer]Init...
Initialized motor count 4
bind port 5761 for UART1
bind port 5762 for UART2
debugInit
unusedPinsInit
```

Successful connection to the simulator will add a line along the lines of

```
[SITL] new fdm 144 t:13.427000 from 0.0.0.0:0
```

## Step 3 - USB HID Controller

Now that the Flight Controller is connected to the simulator, we need to provide input. Running

```
cd msp-node
node emu-dx6-msp.js
```

will start the control interface. At this point, the AUX1 switch should start the propellers on the simulator.

## Step 4 - First Person View

[Outstanding bug](https://github.com/samdrew/betaflight_gazebo/issues/4), means network video stream does not function. If this were working, it should be possible to connect via VLC or another streaming video player to `udp://127.0.0.1:5600`.

### FPV Workaround

Create a python file named qt-fpv.py with the following contents:

```python
# Import necessary gz-transport message and node libraries
from gz.msgs11.image_pb2 import Image
from gz.transport14 import Node

import numpy as np
import cv2  # Optional: Use OpenCV to decode and display the image
import time

# Callback function for the camera topic
def image_callback(msg: Image):
    # Decode the image data (assuming the data is in raw RGB format)
    width = msg.width
    height = msg.height
    data = msg.data  # This will be in byte format

    # Convert byte data to a numpy array and reshape it
    image_array = np.frombuffer(data, dtype=np.uint8).reshape((height, width, 3))

    # Convert from RGB to BGR
    image_bgr = cv2.cvtColor(image_array, cv2.COLOR_RGB2BGR)

    # Display the corrected image
    cv2.imshow("Camera Feed", image_bgr)
    cv2.waitKey(1)  # Display each frame briefly

def main():
    # Create a transport node
    node = Node()

    # Subscribe to the camera topic; replace with your exact camera topic name
    camera_topic = "/world/iris_runway/model/iris_with_gimbal/model/gimbal/link/pitch_link/sensor/camera/image"
    camera_topic = "/world/iris_runway_betaflight/model/iris_with_betaflight/model/gimbal/link/tilt_link/sensor/camera/image"
    node.subscribe(Image, camera_topic, image_callback)

    print("Subscribed to camera topic. Waiting for messages...")

    # Keep the script alive to keep receiving messages
    while True:
        time.sleep(0.1)  # Sleep briefly to allow callbacks to process

if __name__ == "__main__":
    main()
```

Ensure that the relevant python dependencies are installed.

```bash
sudo apt update
sudo apt install python3 python3-pip python3-opencv
```

Then run the script

```bash
python3 qt-fpv.py
```

If the simulation is running, this should bring up a window displaying the FPV camera stream.

# Addendum: Splitting up the Deployment

Different deployment options are possible, but some are difficult, or simply do not work.

## Gazebo over X-forwarding (fails)

Using xQuartz on MacOS to create a X-Forwarding SSH session (`ssh -X`) does not work. xQuartz is limited to OpenGL 2.1, so Ogre2 will not run (requiring OpenGL 3.3), and to the best of my knowledge there isn't another client-side X rendering option for MacOS. When trying to run with the older Ogre as the rendering engine (`gz sim shapes.sdf --render-engine ogre`), a segfault occurs

```
(2024-11-12 10:43:06.163) [info] [RenderEngineManager.cc:455] [GUI] Loading plugin [gz-rendering-ogre]
Stack trace (most recent call last):
#3    Object "[", at 0, in nil
#2    Object "/lib/x86_64-linux-gnu/libc.so.6", at 0x7a7324c4531f, in 
#1    Object "/lib/x86_64-linux-gnu/libgz-tools2-backward.so.2.0.1", at 0x7a7323441c2a, in backward::SignalHandling::sig_handler(int, siginfo_t*, void*)
#0    Object "/lib/x86_64-linux-gnu/libgz-tools2-backward.so.2.0.1", at 0x7a7323441ad9
```

This does not seem to be a workable solution for MacOS (although works fine Linux to Linux).

## Controller Interface

The interface between the controller and the flight controller runs on MSP over TCP. This means it could come from a source other than the machine running the flight controller/simulator. It should be possible to update the script that currently reads /dev/input/jsX on Linux to use the MacOS Joystick interface, however this is not something I have tried to update.

## Betaflight SITL

Betaflight SITL does not explicitly support configuration of ports and interfaces. This may be possible as prior to the build process, however given this also does not build on MacOS this is the least flexible component. It does open ports on 0.0.0.0:9003 and :9004, so should be accessible on network interfaces other than `lo`.