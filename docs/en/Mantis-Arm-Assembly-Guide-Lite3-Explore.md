# Lite3-XH Mantis Robotic Arm Assembly Guide (Lite3 Explore)

| Item | Description |
| --- | --- |
| Product Model | Lite3-XH Mantis Robotic Arm |
| Compatible Platform | DEEP Robotics Lite3 Explore (used with an external host computer) |
| Standard Peripherals | Factory-installed Gripper-A and Orbbec Astra Stereo S U3 depth camera (with camera-side USB cable) |
| Scope | Arm base installation, control cable and pre-installed wrist camera connection to the external host computer, 12V power wiring, and pre-power checks |

> **Safety Notice**: Power off both Lite3 and the external host computer and disconnect all external power before starting assembly. Check screw sizes before tightening, and never pull on cables by force.

---

## Before Starting

Check the included Packing List and verify all six numbered items below:

1. **Lite3-XH Mantis Robotic Arm**: Ships pre-assembled with Gripper-A, Orbbec Astra Stereo S U3 camera and USB cable, ESP32 driver board, and Lite3 Explore mounting base.
2. **Lite3 Explore Wedge Block**: Angled adapter block that sits between the arm base and the Lite3 chassis.
3. **Arm Control Cable (USB-A to USB-C)**: Links the arm driver board USB-C port to a USB port on the external host computer.
4. **Arm Power Cable (XT30 to DC 12V)**: Connects the Lite3 12V power output to the arm power input jack.
5. **Fastener Kit**: Includes 4 × M3×16 base mounting screws, spring washers, and black flat washers.
6. **Document Pouch**: Packing list, certificate of quality, and quick-start & safety card.

![Lite3 Explore Packing List Overview](../assets/assembly/kit-overview-explore.jpg)

Throughout this guide, "front" refers to the forward-facing end of Lite3. Work on a clean, flat bench and store the removed original screws in a safe place.

---

## 1. Remove the Front Expansion Interface Box Screws

1. Confirm that Lite3 is powered off with no external power connected, and set it on a flat, stable workbench.
2. Using a Phillips screwdriver, turn counterclockwise as shown to remove the 2 original front mounting screws on the Lite3 Explore Expansion Interface Box (circled in red below), and store them safely.

![Front Mounting Screws on the Lite3 Explore Expansion Interface Box](../assets/assembly/explore-interface-box-front-screws-en.jpg) ![Removed Front Expansion Interface Box Screws](../assets/assembly/explore-interface-box-screws-removed.jpg)

---

## 2. Install the Robotic Arm Base

### 2.1 Pre-Assemble the Arm Base and Wedge Block

1. Using the exploded diagram below as a guide, gather the arm base, 2 × M3×16 screws, 2 × spring washers, 4 × black flat washers, and the wedge block. Verify the wedge block orientation: **the straight edge faces forward, and the two counterbored mounting tabs face backward with the counterbores facing up**.
2. Seat 2 black flat washers into the wedge block counterbores. Slip a **spring washer first, then a black flat washer** onto each M3×16 screw, and thread both screws down through the front holes of the arm base, the lower black flat washers, and the wedge block until the screw tips peek slightly past the bottom of the wedge block.

![Arm Base Exploded Assembly Diagram (Lite3 Explore)](../assets/assembly/base-exploded-explore-en.jpg)

### 2.2 Align and Fasten the Arm Base

1. Hold the stack together and lower the protruding M3×16 screw tips into the two red-circled front mounting holes on Lite3 along the blue arrows while aligning the rear of the arm base with the front of the Expansion Interface Box. Lightly start both front M3×16 screws clockwise without fully tightening them yet so the rear holes can align easily.

   ![Align Protruding Screws with Front Mounting Holes](../assets/assembly/explore-base-stack-step2.jpg) ![Tighten Front Arm Base Screws Clockwise](../assets/assembly/explore-base-mounted-on-lite3.jpg)

2. Fit a black flat washer onto each of the remaining **2 × M3×16 screws** from the fastener kit, insert them into the rear mounting holes of the arm base (circled in red below), and turn them clockwise as shown to start them lightly. Confirm that the base is straight and centered, then tighten all 4 screws (front and rear) alternately and evenly. Give the base a gentle tug to make sure it sits solid with no wobble or gap.

   ![Tighten Rear M3×16 Arm Base Screws Clockwise](../assets/assembly/explore-base-rear-screws-en.jpg)

---

## 3. Connect the Arm Control Cable (USB-A to USB-C)

1. Take out the included **USB-A to USB-C** arm control cable.
2. Plug the **USB-C end** into the **upper** USB-C port on the arm driver board (marked by the red square below).
3. Plug the **USB-A end** into an available USB port on the external host computer.
4. Route the cable neatly so it clears all arm joints and leg linkages throughout their full range of motion.

![Upper USB-C Port on Arm Driver Board](../assets/assembly/explore-arm-board-usbc-port-en.jpg) ![Control Cable Plugged into Arm Driver Board](../assets/assembly/explore-arm-board-usbc-connected-en.jpg)

---

## 4. Connect the 12V Arm Power Cable

1. Confirm that Lite3 is still powered off.
2. Plug the **XT30 connector** of the power cable into the center **12V** power output port on the rear of the Expansion Interface Box (① red square below).
3. Plug the **DC barrel connector** into the power input jack at the top of the arm driver board (② red square below).
4. Check that both plugs are fully seated and that the cable clears all arm joints and leg linkages throughout their full range of motion.
5. Check the power slide switch at the top of the arm driver board (immediately to the right of the DC power jack) and confirm it is slid right to the **`ON`** position (highlighted below). If left in `OFF`, the driver board will still power on over USB 5V while the servos have no 12V power, causing the host to report a hardware fault (`HARDWARE_FAULT` / `firmware startup fault`) and preventing the arm from moving.

![12V Power Cable Connected Between Center 12V Port and Arm Power Jack](../assets/assembly/explore-power-cable-connected-en.jpg)

![Confirm Arm Driver Board Power Switch Is Slid Right to ON](../assets/assembly/arm-power-switch-on-en.jpg)

---

## 5. Connect the Wrist Camera Cable

The wrist-mounted Orbbec depth camera and its camera-side cable are factory-installed; only the host-side USB connector needs to be plugged in:

1. Route the USB cable neatly along the arm with enough slack for full joint travel so it cannot snag or pull tight.
2. Plug the USB connector into a **USB 3.0** port on the external host computer.

---

## Pre-Power Checklist

Check each item before turning on power:

- [ ] The front M3×16 screws, spring washers, black flat washers, arm base, and wedge block are stacked in order, and both front M3×16 screws and the 2 rear M3×16 screws (with black flat washers) are tight with no wobble.
- [ ] The USB-C end of the arm control cable (USB-A to USB-C) is firmly seated in the upper USB-C port on the arm driver board, and the USB-A end is connected to the external host computer.
- [ ] The XT30-to-DC power cable is firmly seated in both the center 12V output port on the Expansion Interface Box and the arm driver board power jack, and the driver board power switch is slid right to **ON**.
- [ ] The wrist-mounted Orbbec Astra Stereo S U3 camera is secure, its USB cable is plugged into a USB 3.0 port on the external host computer, and enough slack is left along the arm for full joint travel.
- [ ] All cables are neatly dressed and clear all arm joints and leg linkages without pinching, snagging, or pulling.

Next, follow the [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md) to install the host software on the external host computer, start services, and run the initial functional check.

---

## Appendix: Wrist Camera Maintenance and Replacement

- Lite3-XH Mantis ships with the Orbbec Astra Stereo S U3 depth camera, bracket, and USB cable pre-installed—ready to use out of the box with no camera assembly needed.
- If the wrist camera bracket is removed for service or swapped for another compatible camera, verify that all fasteners are tight, lenses are clean, and the USB cable clears every joint position. Re-check configuration and hand-eye calibration per [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md) before resuming one-click grasping.
