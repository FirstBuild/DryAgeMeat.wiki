# Description

In order to interact with the Dry Aging Meat refrigerator, a UI Control interface is necessary. The components are broken down into two components: 

- Raspberry Pi 3
- Manga Screen (v1)

## Manga Screen

The manga screen has three connections: micro HDMI, Mini USB, and 5V/GND power. 

Micro HDMI: Video display connection. 
Mini USB: Presumably, this is to access the digitizer (touch screen) on the Manga screen. 
Power: There exists two connections where two wires, GND and 5V, respectively are connected to an independent 5V 4A power supply. 

## Raspberry Pi 3

The Raspberry Pi (RPi) is used to display any information and support any interactions with the users. It will host a server that will utilize React and Redux to display an interactive UI. 

### Configuring the Manga Screen. 

Instructions can be found in this [link](http://wiki.thing-printer.com/index.php?title=Manga_Screen#Raspberry_Pi).
