If you build your own electric skateboards, you'll know that the current off the shelf remotes are not exactly ideal. Most do not have telemetry data, others are rather expensive for what they are and of course for some reason a lot of them are thumbwheel driven.

In my search for my own personal remote, I've bought, hacked and built several variations including the very popular GT2B mod, the mini remote and I finally stumbled upon SolidGeek's Simple 3D-printed NRF remote (https://github.com/SolidGeek/nRF24-Esk8-Remote & https://www.electric-skateboard.builders/t/simple-3d-printed-nrf-remote-arduino-controlled/28543). I built that as well but really didn't like the thumbwheel.

I ended up hacking a mini remote to hold the electronics in SolidGeek's design but it required extreme creativity in dremeling out the necessary cavity for the new electronics.

![](https://github.com/ModMiniMan/nRF24-Esk8-Remote/blob/master/images/Hacked_MiniRemote_1.jpg)
![](https://github.com/ModMiniMan/nRF24-Esk8-Remote/blob/master/images/Hacked_MiniRemote_2.jpg)

I also really hated the fact that there are a million and one wires to individually solder between all the various components. Thus I began my journey to build my own based on SolidGeek's initial schematic.

This started designing my own custom PCB to hold the electronics (https://easyeda.com/ervinelin/New_Project-35f7bf3537744cda8e1064904f6a78a5), which is a completely new adventure for me. I made some minor mistakes along the way but I am glad it worked out. The latest versions have corrected these mistakes.

![](https://github.com/ModMiniMan/nRF24-Esk8-Remote/blob/master/images/PCBs.jpg)




After building and hacking several together, I ended up with this design of my own based on electronics and software from SolidGeek (available at https://github.com/SolidGeek/nRF24-Esk8-Remote).

The remote I designed has the following features:

A dead man's switch which deactivates the throttle when the remote is not held (safety feature because the trigger can accidentally go off otherwise, ask me how I know)
A mode switch which swaps between displayed data (Speed, distance, battery voltage, Ah drawn, current draw)
Ergonomic OLED display position so you don't need to twist your wrist to read it.
Menu to adjust settings
Programmable deck selection via menu
Calibration of throttle via menu
Ambidextrous design, swap to left hand use by adjusting the script-
Skate bearing used in trigger mechanism for smoother operation as well just a fun detail considering it's meant for an esk8
Hall sensor instead of potentiometer to prevent potential wear of a pot
STLs available at https://www.thingiverse.com/thing:2800544

Youtube video available at https://www.youtube.com/watch?v=gQl7mLMAiAs&feature=youtu.be

Part List available at https://docs.google.com/spreadsheets/d/1vXR9ce0m25Ap6XxzlymFo_pfpIeT2RAqWCypW-a-Jes/edit?usp=sharing

PCB Files available at https://easyeda.com/ervinelin/New_Project-35f7bf3537744cda8e1064904f6a78a5

More info available at (to be updated)
