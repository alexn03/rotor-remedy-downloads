# RotorRemedy

A free RC helicopter simulator for Windows and Linux, made for 3D flying and for the shortest possible delay between your sticks and the screen.

### [⬇ Download the latest version](../../releases/latest)

![Fried Banana in flight over a park, seen from where the pilot stands](pictures/flying.jpg)

## What it does

- **Low delay.** The sticks are read as late as possible in every frame, vsync is off and the frame rate has no limit. The screen shows you the measured delay.
- **A view like at the field.** You stand on the ground, the helicopter looks as large as it would in real life, and the camera moves the way your head does.
- **Real flight physics, 1000 times a second.** The rotor blades bend and stall, the battery sags, the tail runs out of authority, and flying through your own rotor wash shakes the helicopter.
- **Crashes.** Blades snap where they hit, parts fly off and the wreck tumbles. Then it is back to the pad with one key.
- **Live sound.** Worked out from every blade while you fly, with no recordings.
- **Your own transmitter.** Any USB joystick mode works, with a guided setup for sticks and switches. Gamepads and the keyboard work too.
- **Everything is adjustable:** rates, expo, gyro, head speeds, battery, weather and wind, most of it while you fly.

## Seven helicopters

Boiled Egg, Spicy Carrot, Angry Ketchup, Soggy Pickle, Blue Cheese, Fried Banana and Grumpy Grape, from 520 to 700 size.

![The Aircraft page with all seven helicopters](pictures/helicopters.jpg)

## Ten flying sites

Nine photo sites, six of them with real hills you can fly down into, and a simple 3D field.

![The Flying site page with the Alps](pictures/sites.jpg)

## Set it up your way

![The Rates page](pictures/rates.jpg)

![The Controller page with a transmitter that follows your sticks](pictures/controller.jpg)

![The quick menu in flight](pictures/quick-menu.jpg)

## Start

**Windows:** download the `Windows` file, unzip the whole folder to a place you can write to (your Desktop is fine, `Program Files` is not) and start `rotorremedy.exe`.

> The program is not signed, so Windows may say that it "protected your PC". Choose *More info*, then *Run anyway*. The release page lists a checksum for each file, so you can make sure your download is the original.

**Linux:** download the `Linux` file, unpack it and start `./rotorremedy`. It needs a system as new as Ubuntu 24.04.

You need a 64-bit computer and graphics with OpenGL 3.3. There is nothing to install. The simulator works offline and keeps its settings in its own folder. To remove it, delete the folder.

The first start asks for your screen size and sets up your transmitter. `README.txt` in the download has the keys and everything else.

## Good to know

- RotorRemedy is an unofficial hobby project. It is not connected with, or approved by, any maker of helicopters, radios or electronics.
- The program is free to download and use. Its source code is not published. The "Source code" files that GitHub adds to every release hold only this page and its pictures.
- It comes without any warranty. Practice here does not replace the safety rules at a real flying field.
- The pictures were taken on a computer without a graphics card, so ignore the frame rate in them.

## Credits

Flying site photos from [Poly Haven](https://polyhaven.com) (CC0), by Greg Zaal, Grzegorz Wronkowski, Alexander Scholten, Dimitrios Savva, Jarod Guest, Dario Barresi and Andreas Mischok. Hills from the Copernicus elevation model. Built with [raylib](https://www.raylib.com). All licences are in `THIRD_PARTY_LICENSES.txt` in the download.
