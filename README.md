# Aquila · 7-speed dual-clutch transmission

**Presented by Souhail Baccouche** · ENET’Com Sfax · Automotive embedded systems

What happens to engine speed when a car shifts up? In the simulation below, the engine slows down at each upshift while the vehicle continues to accelerate. Aquila makes both signals visible alongside the gear selected by the transmission controller.

[**Download the 25-second replay (MP4, 0.9 MB)**](https://github.com/souhailbaccouche23593968-ship-it/DCT-7-Speed-Showcase/raw/refs/heads/main/aquila-replay.mp4) · [View the Unity cockpit](unity-cockpit.png)

![Recorded acceleration run with vehicle speed in turquoise and engine speed in orange. Seventh gear first appears at 40.45 simulated seconds.](seven-gears.png)

The chart covers a **95-second simulation**. The numbered markers show when each gear first appeared in the recorded data. Seventh gear was first recorded at **40.45 s**, at about **178.5 km/h**. The simulated vehicle continued accelerating and reached **196.69 km/h** during this run.

The video opens with a still of the Unity cockpit. It then replays the first 48 seconds of the recorded Model-in-the-Loop run at 3× speed.

## How the driver closes the loop

In the interactive bench, Unity sends the driver’s pedal inputs through ROS 2. Simulink computes the transmission and vehicle response. The cockpit displays the resulting speed, engine speed and gear so the driver can adjust the next input.

| Unity cockpit | ROS 2 Jazzy | Simulink |
| --- | :---: | --- |
| Driver presses the accelerator or brake | **Commands →** | Controller selects a gear and coordinates the clutches |
| Driver sees speed, rpm and engaged gear | **← Feedback** | Powertrain model computes the vehicle response |

![Unity cockpit in standby, showing the simulated test track and the Comfort and Sport controls](unity-cockpit.png)

*The cockpit is in standby before the driver enables control. Comfort and Sport select engine-speed targets of 2,800 and 4,000 rpm. The acceleration run above is a separate, scripted test.*

## What the tests showed

The AUTOSAR Classic application separates gear selection, shift interlocking and clutch actuation. The checks below cover distinct stages of development.

| Check | Recorded result |
| --- | --- |
| Model-in-the-Loop (MiL) | Gear sequences matched the reference model in all three driving scenarios. |
| Software-in-the-Loop (SiL) | Generated C passed six functional tests on a PC, including a missing gear confirmation and a return to neutral. |
| AUTOSAR interfaces | All 11 ARXML files passed schema validation. |

The next steps are to measure execution time on a target processor (PIL) and test a physical controller against a simulated vehicle (HIL).

## Project access

This portfolio shares selected results and a cockpit view. The source code, Simulink models, Unity project, calibration files and raw test data remain private. A technical walkthrough is available on request.
