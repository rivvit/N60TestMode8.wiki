
![Pasted image 20240531164537](https://github.com/rivvit/N60TestMode8/assets/1877388/f67938a8-d06a-404e-9340-b9b706a012e1)

## Background

I have a lot of VHS tapes sitting in my parents' basement that I would love to digitize in the highest possible quality that I can. I recently learned about the [Domesday Duplicator](https://www.youtube.com/watch?v=QDlbwl3f39Q) project and how it can also be used to back-up the RF signals on VHS tapes, so I set out to tap my Sony SLV-N60 VCR so that I could capture the Video RF and and HiFi RF signals from my tapes. It has a very convenient header on its PCB that breaks out the Video RF and HiFi RF signals...except, as I learned after some investigation, the HiFi RF signal is actually merely an envelope signal derived from the left channel.

I found a [service manual](https://www.manualslib.com/manual/683117/Sony-Slv-Ax10.html) online for the VCR and did some investigating. I noticed that the HiFi RF pin (`HF ADJ`) on the aforementioned header comes from the audio processor IC, the Philips TDA9605H. A quick Google search yielded a [datasheet](https://www.alldatasheet.com/datasheet-pdf/pdf/19619/PHILIPS/TDA9605H.html) for the IC, and after reading over it I saw that there was a test mode that the chip could be put into via I²C to change the output of its `ENVOUT` pin (`HF ADJ`) from the envelope to the direct amplified head signal. After some trial and error, I finally managed to get it working, and I will outline the steps to do that in the sections below.

## Description

The purpose of this mod is to permanently put the Philips TDA9605H audio processor IC in a Sony SLV-N60 VCR (and theoretically other similar models) into test mode #8, which the datasheet states will change the output of its `ENVOUT` pin to the head amplifier output signal, albeit with a -6 dB attenuation compared to the internal signal of the head amplifier output. The `ENVOUT` pin is broken out on the VCR's PCB as `HF ADJ` on header `CN270`. This means that the HiFi RF carrier signals can be directly captured using a device like the [Domesday Duplicator](https://github.com/simoninns/DomesdayDuplicator/wiki), the [MISRC](https://github.com/Stefan-Olt/MISRC), a [CX Card](https://github.com/oyvindln/vhs-decode/wiki/CX-Cards), or a software-defined radio like the [RTL-SDR](https://github.com/oyvindln/vhs-decode/wiki/RTLSDR).

To achieve this you will need to break the I²C traces going to the TDA9605H and insert a microcontroller between it and the primary I²C controller. The microcontroller will have one I²C interface configured with the address of the TDA9605H, which will receive frames from the primary I²C controller. When it receives a frame, it will modify the frame such that the necessary bits for toggling Test Mode 8 are set, then re-transmit it over a second I²C interface directly to the TDA9605H. This means that every frame sent to the audio processor will ensure that it stays in Test Mode 8.

After you have completed the mod, the VCR can be easily wired back for standard operation just by removing the pairs of I²C wires from the breadboard and tying them together. Please see [a note](#notes) on this at the bottom of the page.

**WARNING**: This mod is destructive. You will be breaking two traces on the PCB, and you risk permanently damaging your VCR if you're not careful. Proceed at your own risk!

## Required Materials

### Hardware
1. Soldering station
2. Solder
3. Multimeter
4. Breadboard
5. 2× 4.7 kΩ through-hole resistors
6. Assorted color stranded wire (probably 22 awg or thinner)
7. Wire cutter
8. Wire stripper
9. [Adafruit ItsyBitsy 32u4 - 5V 16MHz](https://www.adafruit.com/product/3677)
10. Micro-USB cable
11. Razor utility knife
12. Kapton tape (optional)

### Software
1. [Arduino IDE](https://www.arduino.cc/en/software)
2. [Adafruit AVR Boards support package for Arduino](https://learn.adafruit.com/introducting-itsy-bitsy-32u4/arduino-ide-setup)
3. [BitBang_I2C library by Larry Bank for Arduino](https://www.arduino.cc/reference/en/libraries/bitbang_i2c/)


## Instructions

### VCR Modification

We need to get access to the bottom side of the PCB in the VCR...

1. Remove the top cover of the VCR.
2. Remove the three wired connections to the front panel.
3. Remove the front panel.
4. Remove the rear panel.
5. Remove the screws that fasten the PCB to the bottom metal chassis.

![remove these screws](https://github.com/rivvit/N60TestMode8/assets/1877388/5bd48069-a80e-4c42-b3b2-6e12102497aa)

6. Lift the PCB assembly away from the bottom chassis piece and carefully flip it over.

We need to cut the traces near the audio processor IC...

1. Remove the metal shield surrounding the audio processor subcircuit.
2. Very carefully cut the traces shown here (to the right of `R304` and `R305`) with a razor utility knife.

![cut traces here](https://github.com/rivvit/N60TestMode8/assets/1877388/95c9fb7b-e558-48ff-b093-b56209990b15)

3. Use your multimeter to verify that there is no continuity between the following locations:
	- `JL373` and `R304`
	- `JL374` and `R305`

Solder the wires for both sets of `SCL` and `SDA` lines. Try to keep the length as short as possible, but make sure that there is enough slack so that you can run the wires out of the back of the VCR and maneuver them to your breadboard (~40-50 cm).

1. Solder wire at `JL373` (`SDA` from VCR's primary I²C node).
2. Solder wire at `JL374` (`SCL` from VCR's primary I²C node).

![primary i2c solder points](https://github.com/rivvit/N60TestMode8/assets/1877388/a478e8f5-e6e5-4e6d-9425-1d52b51b0d59)

3. Solder wire at side of `R304` where trace was cut (`SDA` to TDA9605H).
4. Solder wire at side of `R305` where trace was cut (`SCL` to TDA9605H).

![Pasted image 20240531165932](https://github.com/rivvit/N60TestMode8/assets/1877388/d81b5bc7-e66c-4838-9ac4-378e208dd11d)

5. Apply a strip of Kapton tape over each set of connections.

![Pasted image 20240531170051](https://github.com/rivvit/N60TestMode8/assets/1877388/1578054b-17c5-47f2-adbd-28ca53f418d4)

6. Once again with your multimeter, assure that there is no continuity between each pair of wires.
7. Optional: I haven't tried this, but you should be able to solder wire to the 5V supply line to power the microcontroller from the VCR instead of from USB. *NEVER* connect this wire to the microcontroller while it is connected via USB!
   
![Pasted image 20240531170257](https://github.com/rivvit/N60TestMode8/assets/1877388/7720a2c5-b2b3-44b8-8f38-7fc112db8adc)
   
8. Replace the metal shield over the audio processor.
9. Reassemble the VCR except for the top cover.
10. Cut a wire of similar length and fasten it under this screw to provide a ground reference to the microcontroller.

![Pasted image 20240531170505](https://github.com/rivvit/N60TestMode8/assets/1877388/2afca44c-8569-4200-8959-68cd10b03bcd)

### Breadboard Assembly & Connection

You will probably want to tin the end of all of your stranded wires running from the VCR so that you can easily insert them into the breadboard holes.

1. Solder the header pins onto each side of the 32u4.
2. Insert the 32u4 into the side of the breadboard as shown.   
3. Connect the ground wire that you ran from your VCR to one of the ground pins on the 32u4.
4. Connect one end of each 4.7 kΩ resistor to the `5V` pin on the 32u4, and then connect the other ends of the resistors to GPIO pins `18` and `19` respectively.
5. Connect the pair of I²C wires that you soldered to `JL373` and `JL374` to the respective pins on the 32u4 (`JL373` ->`SDA`, `JL374` -> `SCL`).
6. Connect the pair of I²C wires that you soldered to `R304` and `R305` to the other side of the 32u4 (`R304` -> `19`, `R305` -> `18`).

![fully assembled breadboard](https://github.com/rivvit/N60TestMode8/assets/1877388/772ba2e1-ff44-4384-88ea-e44ade7ed083)

### Software

1. Open the [sketch file](https://github.com/rivvit/N60TestMode8/blob/main/N60TestMode8.ino) in Arduino.
2. Select the ItsyBitsy 32u4 5V board from Tools -> Board.
3. Select the corresponding COM port for the board from Tools -> Port.
4. Optional: set the `ENABLE_LOGGING` flag to `1` to observe frames coming from the primary I²C node in the VCR in Arduino's Serial Monitor.
5. Press the Upload button to compile the project and upload it to the 32u4. When it's finished uploading, it will begin working right away.

From here you can either continue to power the 32u4 from USB every time that you want to use it, or you can power it directly from the optional 5V connection listed above — JUST NOT BOTH AT THE SAME TIME.

## Verification

First and foremost you should be able to see I²C frames coming from the primary I²C interface in the VCR via the Serial Monitor if you enabled logging in the sketch.

```
...
RX 8 bytes: 7 50 7B C0 2 3A 40 40
RX 8 bytes: 7 50 7B C0 2 3A 40 40
RX 8 bytes: 7 50 7B C0 2 3A 40 40
RX 8 bytes: 7 50 7B C0 2 3A 40 40
...
```

You should then be able to use an RTL-SDR to tap the `HF ADJ` pin from the `CN270` header in the VCR and observe/listen to the Left & Right carrier frequencies in an application like [SDR++](https://www.sdrpp.org/) (Direct Sampling "Q branch" option) while a tape with a known HiFi audio track is playing. Please note that there is a DC offset on the output signal, so make sure to use a capacitor to block the offset.

![Test Mode 8 SDR++](https://github.com/rivvit/N60TestMode8/assets/1877388/9ffc3c9d-cf69-4ab0-973b-1bf1107cf225)

## Notes
- After a little bit of testing, this mod appears to introduce a little bit of noise on the analog audio output connections of the VCR when both of the new I2C leads are tied together (e.g. mod chip removed). An easy fix in my case was to simply disconnect the clock line after playback had started. The noise instantly disappeared, and I was able to make a clean recording from the analog outs.