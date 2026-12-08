# Lite3-XH Mantis Robotic Arm Assembly Guide (Lite3 LiDAR)

| Item | Description |
| --- | --- |
| Product Model | Lite3-XH Mantis Robotic Arm |
| Compatible Platform | DEEP Robotics Lite3 LiDAR |
| Standard Peripherals | Factory-installed Gripper-A, Orbbec Astra Stereo S U3 depth camera (with camera-side USB cable), and Lite3 LiDAR integrated top cover |
| Scope | Integrated top cover installation, control cable, pre-installed wrist camera, and 12V power wiring, and pre-power checks |

> **Safety Notice**: Power off Lite3 and disconnect all external power before starting assembly. Never pull on cables by force.

---

## Before Starting

Check the included Packing List and verify all four numbered items below:

1. **Lite3-XH Mantis Robotic Arm**: Ships pre-assembled with Gripper-A, Orbbec Astra Stereo S U3 camera and USB cable, ESP32 driver board, and Lite3 LiDAR integrated top cover.
2. **Arm Control Cable (USB-C to USB-C)**: Links the arm driver board USB-C port to the internal smart-bay USB-C port.
3. **Arm Power Cable (XT30 to DC 12V)**: Connects the Lite3 12V power output to the arm power input jack.
4. **Document Pouch**: Packing list, certificate of quality, and quick-start & safety card.

![Lite3 LiDAR Packing List Overview](../assets/assembly/kit-overview-lidar.jpg)

Throughout this guide, "front" refers to the forward-facing end of Lite3. Work on a clean, flat bench and keep the removed screws in a safe place.

---

## 1. Remove the Smart-Bay Cover

1. Confirm that Lite3 is powered off with no external power connected, and set it on a flat, stable workbench.
2. Using a 2 mm hex key, turn counterclockwise as shown to remove the 4 cover screws located across three sides of the smart bay (circled in red below).
3. Store the 4 original screws safely (they will be reused in Section 4) and carefully lift off the smart-bay cover.

![Smart-Bay Right Side Screw](../assets/assembly/lidar-smart-bay-screws-side2-en.jpg) ![Smart-Bay Rear Screws](../assets/assembly/lidar-smart-bay-screws-rear-en.jpg)
![Smart-Bay Left Side Screw](../assets/assembly/lidar-smart-bay-screws-side1-en.jpg) ![Internal Smart-Bay Mainboard with Cover Removed](../assets/assembly/lidar-smart-bay-opened-board-en.jpg)

---

## 2. Connect the Control Cable Inside the Smart Bay

1. Locate the target USB-C port on the internal smart-bay mainboard (the upper USB-C port marked by the **red square** below and in the magnified view).
2. Plug one end of the included **USB-C to USB-C** control cable into that port.
3. Route the cable forward toward the front of the robot along the blue arrow, **routing around the front metal standoff (never over the top of the standoff)** so it can exit alongside the LiDAR cable through the front **LiDAR port** opening.

![Smart-Bay Mainboard USB-C Port Location and Magnified Detail](../assets/assembly/lidar-smart-bay-usbc-port-detail.jpg)

![Control Cable Connected and Routed Around Front Standoff](../assets/assembly/lidar-smart-bay-usbc-routing-en.jpg)

---

## 3. Reinstall the Smart-Bay Cover and Mount the Integrated Top Cover

1. Confirm that the control cable clears the front metal standoff and exits smoothly alongside the LiDAR cable through the front **LiDAR port** opening. Lower the smart-bay cover back into place and seat it flush with no pinched cables or lifted edges (leave the 4 screws off for now).
2. Orient the integrated top cover so the robotic arm base faces toward the front of Lite3 and the side cutouts line up with the smart-bay ports.
3. Lower the integrated top cover straight down over the smart bay until its base sits flush against the Lite3 chassis, verifying that the control cable still exits cleanly from the front **LiDAR port** opening without pinching against the cover edge.
4. Confirm that the cover sits fully seated and that all side/rear port cutouts and all 4 screw holes align cleanly.

![Smart-Bay Cover Seated with Control Cable Exiting via LiDAR Port](../assets/assembly/lidar-smart-bay-temp-closed-en.jpg) ![Lower Integrated Top Cover Over Smart Bay](../assets/assembly/lidar-integrated-cover-mounted.jpg) ![Integrated Top Cover Seated Flush Against Chassis](../assets/assembly/lidar-integrated-cover-seated.jpg)

---

## 4. Fasten the Smart-Bay Cover and Integrated Top Cover

1. Place the 4 original screws removed in Section 1 into the matching screw holes across three sides of the integrated top cover (circled in red below).
2. Using a 2 mm hex key, turn clockwise as shown to start all 4 screws lightly and verify that all three sides align without binding.
3. Tighten all 4 screws alternately and evenly to secure both the smart-bay cover and the integrated top cover to the Lite3 chassis.

![Tighten Right-Side Screw Clockwise](../assets/assembly/lidar-cover-screws-side2-en.jpg) ![Tighten Rear Screws Clockwise](../assets/assembly/lidar-cover-screws-rear-en.jpg) ![Tighten Left-Side Screw Clockwise](../assets/assembly/lidar-cover-screws-side1-en.jpg)

---

## 5. Connect the Control Cable to the Arm Driver Board

1. Dress the USB-C to USB-C control cable exiting from the front **LiDAR port** opening, feed it through the front pass-through slot of the integrated arm base, pull it out the right side, and guide it up to the arm driver board.
2. Plug the USB-C connector into the **upper** USB-C port on the arm driver board (marked by the red square below).

![Feed Control Cable Through Front Pass-Through Slot](../assets/assembly/lidar-base-cable-passthrough-en.jpg) ![Route Control Cable Out Side of Base Toward Driver Board](../assets/assembly/lidar-base-cable-exited.jpg) ![Upper USB-C Port on Arm Driver Board](../assets/assembly/lidar-board-usbc-port-en.jpg) ![Control Cable Plugged into Upper USB-C Port](../assets/assembly/lidar-board-usbc-connected-en.jpg)

---

## 6. Connect the Wrist Camera Cable

The wrist-mounted Orbbec depth camera and its camera-side cable are factory-installed; only the host-side USB connector needs to be plugged in:

1. Route the USB cable neatly along the arm with enough slack for full joint travel so it cannot snag or pull tight.
2. Plug the USB connector into the **USB 3.0** port on the side of the smart bay (red square below).

![Pre-Installed Wrist Camera Cable Connected to Smart-Bay USB 3.0 Port](../assets/assembly/lidar-camera-usb-connected-en.jpg)

---

## 7. Connect the 12V Arm Power Cable

1. Confirm that Lite3 is still powered off.
2. Plug the **XT30 connector** of the power cable into the center **12V** power port on the side of the smart bay (red square on the left, ① on the right).
3. Plug the **DC barrel connector** into the power input jack at the top of the arm driver board (② on the right).
4. Check that both plugs are fully seated and that the cable clears all arm joints and leg linkages throughout their full range of motion.
5. Check the power slide switch at the top of the arm driver board (immediately to the right of the DC power jack) and confirm it is slid right to the **`ON`** position (highlighted below). If left in `OFF`, the driver board will still power on over USB 5V while the servos have no 12V power, causing the host to report a hardware fault (`HARDWARE_FAULT` / `firmware startup fault`) and preventing the arm from moving.

![Lite3 Center 12V Power Port Close-Up](../assets/assembly/lidar-power-12v-port-en.jpg) ![12V Power Cable Connected Between Center 12V Port and Arm Power Jack](../assets/assembly/lidar-power-cable-connected-en.jpg)

![Confirm Arm Driver Board Power Switch Is Slid Right to ON](../assets/assembly/arm-power-switch-on-en.jpg)

> **Caution**: On some Lite3 production batches, the printed voltage labels on the power output ports may be reversed relative to actual output voltages. Always measure with a multimeter before connecting anything to the 5V or 24V ports.

---

## Pre-Power Checklist

Check each item before turning on power:

- [ ] The integrated top cover sits fully seated with all side and rear port cutouts aligned, and all 4 original screws are tightened evenly with no play.
- [ ] The USB-C control cable clears the front metal standoff, exits smoothly through the front LiDAR port opening and base pass-through slot, and is not pinched by either cover.
- [ ] The control cable is firmly plugged into the upper USB-C port on the arm driver board.
- [ ] The wrist-mounted Orbbec Astra Stereo S U3 camera is secure, its USB cable is plugged into the smart-bay USB 3.0 port, and the cable clears all arm motion.
- [ ] The XT30-to-DC power cable is firmly seated in both the center 12V port on the smart bay and the arm driver board power jack, and the driver board power switch is slid right to **ON**.

Next, follow the [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md) to install the host software, start services, and run the initial functional check.

---

## Appendix: Wrist Camera Maintenance and Replacement

- Lite3-XH Mantis ships with the Orbbec Astra Stereo S U3 depth camera, bracket, and USB cable pre-installed—ready to use out of the box with no camera assembly needed.
- If the wrist camera bracket is removed for service or swapped for another compatible camera, verify that all fasteners are tight, lenses are clean, and the USB cable clears every joint position. Re-check configuration and hand-eye calibration per [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md) before resuming one-click grasping.
