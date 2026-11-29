<div align="center">

# Self-Driving Logic Simulator

**A top-down highway sandbox for the decision logic behind a self-driving car.**

A simulated laser rangefinder measures the gap to the car ahead, side sensors check the neighbouring lanes,<br>
and the autopilot keeps its following distance and refuses unsafe lane changes. C# and Windows Forms.

[Features](#features) &nbsp;·&nbsp; [How it works](#how-it-works) &nbsp;·&nbsp; [Build and run](#build-and-run) &nbsp;·&nbsp; [Contributing](#contributing)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
![C#](https://img.shields.io/badge/C%23-.NET%206-512bd4?style=flat-square&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/UI-Windows%20Forms-0078d4?style=flat-square&logo=windows&logoColor=white)
[![Stars](https://img.shields.io/github/stars/neomorrison/Self-Driving-Logic-Simulator?style=flat-square)](https://github.com/neomorrison/Self-Driving-Logic-Simulator/stargazers)

<br>

<img src="https://github.com/neomorrison/Self-Driving-Logic-Simulator/assets/44535532/761435d7-5ba1-4149-81e9-f41332c41b30" alt="Three-lane highway with the blue self-driving car, its laser line and lane sensors, red traffic and the control panel" width="100%">

</div>

## Why

Self-driving systems are usually explained with either hand-waving or a full robotics stack. This sits in between: a small program where you can watch the core rules (keep a safe gap, only change lanes when the lane is clear) run frame by frame, poke the car in front, and see the autopilot react.

## Features

- **Forward laser.** A 200-pixel ray from the self-driving car's nose detects the nearest car ahead and reports the distance.
- **Adaptive following distance.** The autopilot brakes when the gap drops below your setting and speeds up when the road ahead is clear. A slider changes the gap live.
- **Safe lane changes.** Side sensors watch the left and right lanes. Lane change requests into a blocked lane are refused and logged.
- **A target car you drive.** Accelerate and brake the car in front to test how the autopilot keeps up.
- **Three-lane highway** with scrolling lane markings and traffic in the side lanes.
- **Sensor overlay.** Toggle the laser and side sensors on or off, with an event log and a crash warning.

## How it works

Everything runs on a 100 ms WinForms `Timer` and is drawn with GDI+ in `Form1.cs`.

**Sensing.** Each tick, `DrawLaser` builds a thin rectangle for the forward ray and two rectangles beside the car for the adjacent lanes, then tests them against every other car's bounding box with `Rectangle.IntersectsWith`. When several cars cross the ray it keeps the closest one and turns that into a distance reading. A negative distance means the cars overlap and the log reports a crash.

**Driving.** The autopilot is two rules: if a car is detected closer than the following distance, decelerate; if the gap is larger than the following distance, accelerate. The target car has its own simple acceleration and drag, so you can make it brake hard and watch the gap close.

**Lane changes.** The car tracks which of the three lanes it is in. A left or right request only moves it if that side's sensor is clear and it is not already in the outer lane.

## Build and run

Requires Windows and the [.NET 6 SDK](https://dotnet.microsoft.com/download) (or Visual Studio 2022 with the .NET desktop workload).

```bash
git clone https://github.com/neomorrison/Self-Driving-Logic-Simulator.git
cd Self-Driving-Logic-Simulator
dotnet run --project "Self Driving.csproj"
```

Or open `Self Driving.sln` in Visual Studio and press F5.

**Using it:** press **Start**, then hold **Accelerate** or **Brake** to drive the red target car. Drag the **Following Distance** slider, and use **LEFT** / **RIGHT** to ask the self-driving car to change lanes.

## Project structure

```
Form1.cs            simulation loop, sensors, autopilot rules, controls
Form1.Designer.cs   the window layout
Program.cs          entry point
Self Driving.csproj .NET 6 Windows Forms project
```

## Contributing

Issues and pull requests are welcome. Good first ideas:

- move the traffic in the side lanes so lane changes become a real decision
- let the autopilot decide on its own to overtake a slow car
- replace the fixed speed steps with smooth acceleration and a time-gap rule
- remove the committed `bin/` and `obj/` folders and add a `.gitignore`

If this helped you explain how a self-driving car decides, a ⭐ helps other people find it.

## License

[MIT](LICENSE)
