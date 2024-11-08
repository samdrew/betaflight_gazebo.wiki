There is a useful Github [Gist](https://gist.github.com/samdrew/628efd4113b8f65ce7d6d75bc2275444) provided by [cs8425](https://gist.github.com/cs8425/) ([Youtube](https://www.youtube.com/channel/UCzwqYfPNrI4iTBHZn6HZRag)), who has been posting resources for this use-case for longer than most others.

My fork is available [here](https://gist.github.com/samdrew/628efd4113b8f65ce7d6d75bc2275444), which changes the channel mappings to match Betaflight default, and updates the joystick input device. [Download](https://gist.github.com/samdrew/628efd4113b8f65ce7d6d75bc2275444/archive/3867f8c648d1325a6d846be2c5a1b78a58725bcc.zip) or clone (`git clone https://gist.github.com/628efd4113b8f65ce7d6d75bc2275444.git`) the gist, and we can get it running.

# Setting up MSP-Node

Note, ordering is important. It must be

1. Configured correctly, with dependencies
2. Controller connected
3. Betaflight SITL running and configured
4. Executed

Configuration should only be required once, while the other requirements will be necessary every time this is run.

## Configuration

Start by renaming the directory to something useful

```
mv 628efd4113b8f65ce7d6d75bc2275444 msp-node
```

Next, we need to confirm what the controller input will be. Type `ls /dev/input/js*`. This will likely return 0 or 1 result (using Ubuntu in Parallels, I get one result). If you already have a single joystick listed then the configuration should be correct.

If you get zero results (ie "`ls: cannot access '/dev/input/js*': No such file or directory`") then it is necessary to edit emu-dx6-msp.js line 144 (`vi emu-dx6-msp.js +144`, or your preferred editor), to change the joystick id from `1` to `0`.

The last point of configuration in emu-dx6-msp.js is if you are running it on a different machine from your Betaflight SITL, the IP address and port of the UART2 interface on the Betaflight SITL instance can be configured at the top of the file.

Finally ensure you have NodeJS installed

```bash
sudo apt update
sudo apt install nodejs
```

Running the script at this point will result in an error due to an unconnected controller, but demonstrates that the script executes.

```
$ node emu-dx6-msp.js
node:events:495
      throw er; // Unhandled 'error' event
      ^
```

## Controller Connected

Connect your USB HID Controller to your computer and ensure that it has USB Passthrough enabled to your VM running the msp-node script. Verify that it has succeeded by checking for an additional `js` device listed under `/dev/inputs/`.

### Controller Connection (Detailed)

Using a RadioMaster TX16 MKII running EdgeTX and similar devices, connecting the controller to a VM can also be fiddly, so the following is a step-by-step guide that avoids the normal issues. 

1. Power on controller
2. Connect USB-C cable to port on top of Controller
3. Connect the controller to your Mac via a USB-A port (The controller does not recognise USB-C to USB-C connections). This means you will have to use a USB Hub or a USB-A to USB-C dongle attached to your computer.
4. Select USB Joystick (HID) device on your Controller interface.
5. Configure passthrough of the device to the correct VM. In Parallels the following window comes up 

<img width="684" alt="USB Joystick" src="https://github.com/user-attachments/assets/ea4d707d-3c7b-4ee3-8352-04657e12d4cd">

This should now be listed as an additional device under `/dev/inputs/` for your VM.
