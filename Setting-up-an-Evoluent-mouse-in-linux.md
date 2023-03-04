# Setting up an Evoluent Mouse

This requires xinput. Make sure its installed first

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

Run `xinput get-button-map` this should return something like `1 2 3 4 5 6 7 8 9 10`. Each one of these numbers map to a button on the mouse.

