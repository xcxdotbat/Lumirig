# Lumirig

One Windows 11 app for your RGB lighting, macros, device batteries, PC sensors and graphics card.

Lumirig lists the devices connected to your PC and puts their controls in one window. It works alongside software such as Corsair iCUE when you have it, and talks to Windows or the device directly where it can.

> **Status: in development.** There is no public release yet. This page describes what the first version is being built to do. Details may change after testing on real hardware.

## AI Notice
- This application was made with the help of Opus 5.6 Source code is fully available for viewing and recommended if you're unsure about using this product 

## Features

- **Live device list.** Shows what is connected right now and updates when you plug in, unplug or swap something.
- **Lighting.** Solid, breathe, wave, color cycle, key ripple and GPU heat effects, with color, speed and brightness controls. Sync every supported device or set each one separately.
- **iCUE live.** Follows the preset or mural currently running in iCUE.
- **Batteries.** Battery level and connection quality for supported wireless devices, with a low battery warning.
- **Taskbar strip.** Battery levels and GPU temperature beside the clock, plus an optional tray icon.
- **Macros.** One key or mouse button can press keys, type text, wait, open apps, mute the microphone or change lighting. A macro can be limited to one app.
- **Sensors.** Fan speeds, temperatures, power and voltage, with the lowest and highest readings.
- **Graphics card.** Fan curve, power limit and clock offsets for NVIDIA cards.
- **Light and dark mode.** Both use an aurora background.

## Showcase

![Lumirig showing connected devices and batteries in light and dark mode]([Preview-Pictures/showcase-1-devices.png](https://github.com/xcxdotbat/Lumirig/blob/933f3583205398e539e71c3f2da96e6063aeab07/Preview-Pictures/showcase-1-devices.png))

![Lumirig lighting screen with keyboard colors and effects]([Preview-Pictures/showcase-2-lighting.png](https://github.com/xcxdotbat/Lumirig/blob/933f3583205398e539e71c3f2da96e6063aeab07/Preview-Pictures/showcase-2-lighting.png))

![Lumirig GPU fan curve with live fan speeds and temperatures]([Preview-Pictures/showcase-3-gpu-and-sensors.png](https://github.com/xcxdotbat/Lumirig/blob/933f3583205398e539e71c3f2da96e6063aeab07/Preview-Pictures/showcase-3-gpu-and-sensors.png))

![Lumirig macro editor with a five-step macro]([Preview-Pictures/showcase-4-macros.png](https://github.com/xcxdotbat/Lumirig/blob/933f3583205398e539e71c3f2da96e6063aeab07/Preview-Pictures/showcase-4-macros.png))

![Lumirig battery strip on the Windows taskbar with its pop-up]([Preview-Pictures/showcase-5-taskbar.png](https://github.com/xcxdotbat/Lumirig/blob/933f3583205398e539e71c3f2da96e6063aeab07/Preview-Pictures/showcase-5-taskbar.png))

*Design previews with sample readings. The finished app may look different.*

## How it works

For each device, Lumirig uses the best source available:

1. **The brand's own software**, if it is running and lets other apps connect.
2. **Windows or the device itself**, if that software is not there.
3. **"Not available"**, with a short reason, if neither works. Lumirig never fills a gap with a made-up reading.

Support for each brand is a separate add-on, so a problem with one brand should not affect the others.

### Administrator rights

The main app runs without administrator rights. Changing GPU fan speed, power or clocks needs them, so a small separate helper handles only those changes. Windows asks for your approval before the first one.

## Supported software and hardware

| Brand or system | What it covers | What you need | Status |
|---|---|---|---|
| Corsair | Lighting, iCUE live | iCUE installed and running | Planned for first version |
| Corsair iCUE sensor log | Fan, temperature, power and voltage readings that iCUE offers on your PC | Sensor logging turned on in iCUE | Planned for first version |
| Logitech | Battery and connection quality for supported wireless mice | Nothing extra. G HUB is not required | Planned for first version |
| NVIDIA | GPU readings, fan curve, power limit, clocks | NVIDIA driver | Planned for first version |
| Windows Dynamic Lighting | Lighting on compatible devices from any brand | Windows 11 and a compatible device | Planned for first version |
| Razer | Lighting, battery | To be confirmed. Lighting is expected to need Synapse | Later, experimental |
| HyperX | To be confirmed | To be confirmed | Later, experimental |
| ASUS | To be confirmed | To be confirmed | Later, experimental |

Devices from other brands should still appear by name, and macros work with any keyboard. "Experimental" means the add-on has not been confirmed by someone who owns the hardware.

## Setting up

**Before you start**

- Windows 11
- An up-to-date NVIDIA driver, if you want the graphics card features
- iCUE, if you have Corsair lighting

**Steps**

1. Download the zip from the Releases page and extract it to a folder you want to keep.
2. Open Lumirig. Windows may show an "unknown publisher" warning because the app is not signed with a paid certificate. Only continue if you downloaded it from this repository.
3. Check that your devices appear on the **Desk** screen. Select **Scan again** if one is missing.
4. For Corsair lighting, keep iCUE running and allow other apps to control lighting if iCUE asks.
5. For CPU, fan and voltage readings, open iCUE's settings, choose **Sensor Logging** and select the sensors you want.
6. For Dynamic Lighting devices, open Windows **Settings > Personalization > Dynamic Lighting**. If another app is controlling your lights, move Lumirig above it under **Background light control**.
7. Choose what appears beside the clock on the **Taskbar** screen.

## What to expect

- **Some values will say "not available".** What can be read depends on the device and the software you have installed.
- **Connection bars are not radio signal strength.** They show how reliably a device answers Lumirig.
- **iCUE presets and murals can be followed, not switched.** You still choose them in iCUE.
- **Some GPU lighting will not work.** Fan and clock controls are separate from lighting.
- **Power readings cover the CPU and GPU.** USB devices do not report the power they use.
- **Macros do not work inside programs running as administrator.** This includes some games.
- **Two lighting apps can conflict.** If lights flicker, close the other app or turn that device off in Lumirig.
- **The taskbar strip sits on top of the taskbar.** Windows 11 does not let apps build into it.

## Safety

- **Overclocking can cause crashes.** Change clocks in small steps. New clock settings are reversed after 15 seconds unless you keep them.
- **Fans return to automatic control when Lumirig closes**, unless you turn that option off.
- **Some online games ban macros.** Check the rules of any game before using them.

## Help improve support

Reports from people with Razer, HyperX, ASUS and other hardware are especially useful. When you open an issue, please include:

- The exact device model
- Whether it is wired, Bluetooth or uses a USB receiver
- Which brand software is installed and whether it was running
- What you expected and what happened

## Trademarks

Lumirig is an independent project. It is not affiliated with or endorsed by Corsair, Logitech, NVIDIA, Razer, HyperX, ASUS or Microsoft. Product names belong to their owners.
