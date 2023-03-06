This requires xinput. Make sure its installed first

# TLDR

Use `lsusb` to find the id of the mouse. (ex: 1a7c:0191)

Create the an xorg config file:
```
sudo touch /usr/share/X11/xorg.conf.d/evoluent-mouse.conf
sudo nano /usr/share/X11/xorg.conf.d/evoluent-mouse.conf
```
and paste in the following with the id you found:
```
Section "InputClass"
Identifier "Evoluent"
MatchUSBID "1a7c:0191"
Option "ButtonMapping" "1 3 2 4 5 6 7 0 9 8"
EndSection
```
Note: shout out to [this guide](https://linuxhint.com/map-a-mouse-button-in-linux/) where I learned how most of this works.

# How it works

## Part 1: Find your mouse

Run `xinput list` to get a list of input devices. This should look something like:

```
⎡ Virtual core pointer                    	id=2	[master pointer  (3)]
⎜   ↳ Virtual core XTEST pointer              	id=4	[slave  pointer  (2)]
⎜   ↳ Evoluent VerticalMouse 4                	id=8	[slave  pointer  (2)]
⎜   ↳ ROYUAN GamaKay LK67 Keyboard Consumer Control	id=10	[slave  pointer  (2)]
⎜   ↳ ROYUAN GamaKay LK67 Keyboard Mouse      	id=13	[slave  pointer  (2)]
⎣ Virtual core keyboard                   	id=3	[master keyboard (2)]

```

We're looking for the line that reads "⎜   ↳ Evoluent VerticalMouse 4 id=8	[slave  pointer  (2)]". The important part is `id=8`. Remember that id.

## Take a look at the default layout

Run `xinput get-button-map 8` Where "8" is the code you found earlier. This should return something like `1 2 3 4 5 6 7 8 9 10`. Each one of these codes map to a button on the mouse.

## Figure out the buttons

you can run xinput list 8 to get a detailed description of each button. This includes each button's label. On my evoluent mouse this was "Button Left" "Button Middle" "Button Right" "Button Wheel Up" "Button Wheel Down" "Button Horiz Wheel Left" "Button Horiz Wheel Right" "Button Side" "Button Extra" "Button Forward"

Even with these descriptions, it still may be difficult to know which button is which. To figure it out for sure, use xinput test.

### Testing the mouse

You can use `xinput test 8`. While this is running, xinput will print whatever your mouse is doing to your terminal. Every movement and click will be printed, so try not to move the mouse too much. You can click each button to figure out their codes. For example, if you left-click, you should see
```
button press   1 
button release 1 
```
Which means the code 1 maps to your left click. 

Evoluent mice use three buttons, So left click is 1, middle click is 2, and right click is 3. I like to swap buttons 2 and 3 to make it feel more like a regular 2-button mouse. I also want the button under my thumb (button 10 in the map) to be my back button. So Ill swap buttons 6 and 10

## Remap the buttons
You can run `xinput set-button-map 8 1 3 2 4 5 6 7 0 9 8` to remap the buttons. In this example I've swapped buttons 2 & 3, and buttons 10 and 8. And Ive straight up disabled button 8.

## Disabling buttons

If some buttons arent working properly, you can replace them with '0'. My mouse is a bit old, and its forward button (button 8) doesnt always click properly when I use it. Id rather just disable it, rather than deal with janky inputs.

## Making the changes permanent

Run lsusb to get a list of devices, it will look like
```
Bus 004 Device 005: ID 2833:0083 Oculus VR, Inc. Quest
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 006 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 003 Device 002: ID 0b05:189d ASUSTek Computer, Inc. Xonar SoundCard
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 005 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 003: ID 0461:4002 Primax Electronics, Ltd GamaKay LK67 Keyboard
Bus 001 Device 002: ID 045e:028e Microsoft Corp. Xbox360 Controller
Bus 001 Device 004: ID 1a7c:0191 Evoluent VerticalMouse 4
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
We're looking for this line

`Bus 001 Device 004: ID 1a7c:0191 Evoluent VerticalMouse 4`. In particular, we're looking for the device id '1a7c:0191'

### Make a new xorg config file

We'll need to make a new file in the xorg.conf.d folder. To do this run `sudo touch /usr/share/X11/xorg.conf.d/evoluent-mouse.conf` Where 'evoluent-mouse.conf' is the name you want to give the file (it can be anything)

Then open that file in your editor of choice (required sudo), then paste in
```
Section "InputClass"
Identifier "Evoluent"
MatchUSBID "1a7c:0191"
Option "ButtonMapping" "1 3 2 4 5 6 7 0 9 8"
EndSection
```
Replace the MatchUSBID value with the id you found from lsusb. and the Option "ButtonMapping" value with your mapping.
