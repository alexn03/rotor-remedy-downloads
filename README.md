# RotorRemedy

A free RC helicopter simulator for Windows, Mac and Linux, made for 3D flying and for the shortest possible delay between your sticks and the screen.

### [⬇ Download the latest version](../../releases/latest)

![The Golden Monkey in flight in front of the Alps, seen from where the pilot stands](pictures/flying.jpg)

## What it does

- **Low delay.** The sticks are read as late as possible in every frame, vsync is off and the frame rate has no limit. The screen shows you the measured delay.
- **A view like at the field.** You stand on the ground, the helicopter looks as large as it would in real life, and the camera moves the way your head does.
- **Real flight physics, 1000 times a second.** The rotor blades bend and stall, the battery sags, the tail runs out of authority, and flying through your own rotor wash shakes the helicopter. Hover low and a cushion of air builds under the rotor, upright or inverted.
- **Crashes.** Blades snap where they hit, parts fly off and the wreck tumbles. Then it is back to the pad with one key.
- **Live sound.** The rotor is worked out from every blade while you fly. Landings and crashes are real recordings, one for every hit.
- **Practice.** 16 drills, from the first hover to tic-tocs, funnels, autorotations and piroflips. They start from the same spot every time, and most give you a score.
- **Replay.** Watch your last flight or crash in slow motion and save the best part as a video clip.
- **Your own transmitter.** Any USB joystick mode works, with a guided setup for sticks and switches. Gamepads and the keyboard work too.
- **Everything is adjustable:** rates, expo, gyro, head speeds, battery, weather and wind, most of it while you fly.

## Six helicopters

Ristretto, Shakerato and Doppio, named after Italian coffees, and Gunpowder, Silver Needle and Golden Monkey, named after Chinese teas. From 520 to 700 size.

![The Aircraft page with all six helicopters](pictures/helicopters.jpg)

Nine sets of blades and twelve colour schemes fit every one of them.

![The Blades page, with the underside of the Stardrift blades](pictures/blades.jpg)

## Practice

Funnels go round a real pole that fills with light when you fly them well.

![A nose-down funnel round the pole](pictures/funnel.jpg)

## Eight flying sites

Made from photos, six of them with real hills you can fly down into. All of them by day and by night: at night the LEDs in the rotor blades show you the helicopter, in the colours and patterns you choose.

![The Flying site page with the Alps](pictures/sites.jpg)

![Night at the lake, with LED blades](pictures/night.jpg)

## Set it up your way

![The Rates page](pictures/rates.jpg)

![The Controller page with a transmitter that follows your sticks](pictures/controller.jpg)

![The quick menu in flight](pictures/quick-menu.jpg)

## Start

**Windows:** download the `Windows` file, unzip the whole folder to a place you can write to (your Desktop is fine, `Program Files` is not) and start `rotorremedy.exe`.

> The program is not signed, so Windows may say that it "protected your PC". Choose *More info*, then *Run anyway*. The release page lists a checksum for each file, so you can make sure your download is the original.

**Linux:** download the `Linux` file, unpack it and start `./rotorremedy`. It needs a system as new as Ubuntu 24.04.

**Mac:** download the `Mac` file, unzip it, move RotorRemedy to your Applications folder and open it. It runs on Apple and Intel chips from macOS 11 on. It cannot save clips from the replay yet; everything else is the same.

> The app is not signed here either, so the first time macOS refuses to open it. Choose *Done*, open *System Settings → Privacy & Security*, scroll down and choose *Open Anyway*. Up to macOS 14, right-click the app and choose *Open* instead.

You need a 64-bit computer and graphics with OpenGL 3.3. There is nothing to install. The simulator works offline and keeps its settings in its own folder, on a Mac in `Library/Application Support/RotorRemedy` in your home folder. To remove it, delete the folder.

The first start asks for your screen size and sets up your transmitter. `README.txt` in the download has the keys and everything else.

## Good to know

- RotorRemedy is an unofficial hobby project. It is not connected with, or approved by, any maker of helicopters, radios or electronics.
- The program is free to download and use. Its source code is not published. The "Source code" files that GitHub adds to every release hold only this page and its pictures.
- It comes without any warranty. Practice here does not replace the safety rules at a real flying field.

## Credits

Flying site photos from [Poly Haven](https://polyhaven.com) (CC0), by Greg Zaal, Grzegorz Wronkowski, Alexander Scholten, Dimitrios Savva, Jarod Guest, Dario Barresi and Andreas Mischok. Hills from the Copernicus elevation model. Built with [raylib](https://www.raylib.com). Landings and crashes are made from public domain recordings (CC0), listed in `sounds/SOURCES.txt`. All licences are in `THIRD_PARTY_LICENSES.txt` in the download.
