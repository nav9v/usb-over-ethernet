# usb extender over ethernet

this is the story of how i stretched a usb port about 4.5 meters across the room using a leftover ethernet cable, a couple of connectors, and one fat capacitor.

<p align="center">
  <img src="assets/full-build-overview.jpg" alt="the finished extender coiled up, a usb male on one end and a keystone jack with a usb female and capacitor on the other" width="480">
</p>

## the idea

i had a usb device that needed to live a few meters from the machine, and no extender lying around.
what i did have was a spare cat5e run and a box of rj45 keystone jacks.
usb really only needs four wires to work, power, ground, and the two data lines.
ethernet hands me eight, so there was plenty of copper to play with.
the plan was simple, carry usb down the ethernet cable and put a usb port back on the far end.

## what i used

my build is 4.5 meters of cat5e/cat6, solid copper, 23 awg.
i put a usb type-a male on the source end and a usb type-a female on the device end.
in the middle i used an rj45 keystone jack and a matching wall socket so the run stays modular.
across the female port i added a single 470 µf, 16 v electrolytic capacitor.
that capacitor is the part most people skip, and it's the whole reason the far end stays stable under load.
i'd keep a run like this under about 5 meters, past that the voltage drop starts fighting you.

## the wiring

for the wiring, i mapped usb's four signals onto ethernet's eight wires using t-568b as the reference.
power and ground each get a full pair bonded together, which drops resistance and helps the 5 volts survive the trip.
the two data lines each ride a single wire, since they carry signal and not current.
the blue pair sits unused, so i just trim it back and insulate it.

<p align="center">
  <img src="assets/wiring-diagram.png" alt="wiring diagram showing the rj45 t-568b pinout, the usb type-a pinout, and the capacitor across vcc and ground" width="480">
</p>

here's how the eight wires land:

| usb signal | ethernet wires (t-568b) | pins | how |
|---|---|---|---|
| vcc (+5v) | orange + white/orange | 1 + 2 | bonded pair |
| d- | white/green | 3 | single wire |
| d+ | green | 6 | single wire |
| gnd | brown + white/brown | 7 + 8 | bonded pair |
| unused | blue + white/blue | 4 + 5 | trim and insulate |

## the capacitor

for the capacitor, the thing it fixes is voltage sag.
solid copper helps, but a few meters of thin wire still drops voltage every time the device pulls current.
the cap sits right across vcc and ground at the female port and works as a small local reservoir.
when the device suddenly draws more, the cap dumps charge and smooths the dip before it turns into a brownout.
i used one cap only, positive leg to vcc, negative leg to ground, with the leads kept short.

here's roughly what i'd reach for at other lengths and loads:

| length | awg | capacitor | rating | max load |
|---|---|---|---|---|
| 1-3 m | 24 | 100 µf | 10 v | 500 ma |
| 1-3 m | 23 | 220 µf | 16 v | 900 ma |
| 3-5 m | 24 | 330 µf | 16 v | 500 ma |
| 3-5 m | 23 | 470 µf | 16 v | 900 ma (my build) |
| 5-7 m | 24 | 470 µf | 16 v | 300 ma |
| 5-7 m | 23 | 680 µf | 16 v | 500 ma |
| 7-10 m | 24 | 1000 µf | 16 v | 100 ma |
| 7-10 m | 23 | 2200 µf | 25 v | 300 ma |

## building the source end

for the source end, i stripped back the outer jacket and untwisted the four pairs.
i bonded orange and white/orange together and soldered them to the vcc leg of the usb male.
white/green went to d-, and green went to d+.
i bonded brown and white/brown together for ground.
the blue pair got trimmed and tucked out of the way.
then i drowned the whole joint in hot glue and heatshrink so nothing shorts or flexes loose.

<p align="center">
  <img src="assets/male-usb-end-solder.jpg" alt="the male usb connector soldered to the bonded ethernet pairs and sealed in hot glue" width="480">
</p>

## the rj45 join in the middle

for the middle, i punched the cable down into an rj45 keystone jack in straight t-568b order.
the jack has the color map printed right on it, so most of the work is just matching wire to label.
the matching wall socket on the other side gets punched down identically, one to one.
that keeps the whole thing modular, so i can unplug it and re-route it like any normal ethernet drop.

<p align="center">
  <img src="assets/keystone-jack-color-guide.jpg" alt="an rj45 keystone jack with the ethernet wires fanned out and the printed color code visible" width="480">
</p>

<p align="center">
  <img src="assets/keystone-jack-rj45-connected.jpg" alt="the keystone jack with an rj45 plug pushed into it, made in india marking visible" width="480">
</p>

## the device end

for the device end, i ran short jumpers from the socket over to the usb female port.
pins 1 and 2 bonded to vcc, pin 3 to d-, pin 6 to d+, and pins 7 and 8 bonded to ground.
then i soldered the capacitor straight across the vcc and ground nodes, positive to vcc.
i kept the cap leads short so it tucks in tight against the port.
one more round of hot glue and heatshrink, and the end was sealed.

<p align="center">
  <img src="assets/female-usb-power-capacitor.jpg" alt="the female usb end with the 470 microfarad capacitor, showing the power side of the keystone punchdown" width="480">
</p>

<p align="center">
  <img src="assets/female-usb-datapins-capacitor.jpg" alt="the same female usb end from the data side, showing the green and orange pairs on pins 3 and 6" width="480">
</p>

<p align="center">
  <img src="assets/female-usb-solder-closeup.jpg" alt="a macro close-up of the female usb port with the capacitor soldered across the power pins" width="480">
</p>

## testing before i trusted it

for testing, i checked continuity first and made sure vcc and ground read open, not shorted.
then i powered it up and measured across the female port, looking for something in the 4.85 to 5.25 volt range.
i plugged in a cheap mouse before anything else, since losing a mouse beats frying something expensive.
it enumerated, held its voltage under load, and stayed stable.

## does it work

it works.
my run is 4.5 meters of cat5e/cat6, solid copper 23 awg, with a 470 µf 16 v cap across the female port.
it isn't usb 3 speeds and it isn't to spec, but for a low-power device down a long desk it does exactly the job.
if you copy this, treat it as a hobby hack, keep the load modest, and check your voltage before you plug in anything you care about.
