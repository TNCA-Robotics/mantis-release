# Lite3-XH Mantis Robotic Arm Assembly Guide (Lite3 Pro)

| Item | Description |
| --- | --- |
| Product Model | Lite3-XH Mantis Robotic Arm |
| Compatible Platform | DEEP Robotics Lite3 Pro |
| Standard Peripherals | Factory-installed Gripper-A and Orbbec Astra Stereo S U3 depth camera (with camera-side USB cable) |
| Scope | D435 camera relocation, smart-bay cable routing, arm base installation, final wiring, and pre-power checks |

> **Safety Notice**: Power off Lite3 and disconnect all external power before starting assembly. Check screw sizes before tightening, and never pull on cables by force.

---

## Before Starting

Check the included Packing List and verify all six numbered items below:

1. **Lite3-XH Mantis Robotic Arm**: Ships pre-assembled with Gripper-A, Orbbec Astra Stereo S U3 camera and USB cable, ESP32 driver board, and Lite3 Pro mounting base.
2. **Lite3 Pro Wedge Block**: Angled adapter block that sits between the arm base and the Lite3 chassis.
3. **Arm Control Cable (USB-C to USB-C)**: Links the arm driver board USB-C port to the internal smart-bay USB-C port.
4. **Arm Power Cable (XT30 to DC 12V)**: Connects the Lite3 12V power output to the arm power input jack.
5. **Fastener Kit**: Includes 4 × M3×16 base mounting screws, spring washers, and black flat washers.
6. **Document Pouch**: Packing list, certificate of quality, and quick-start & safety card.

![Lite3 Pro Packing List Overview](../assets/assembly/kit-overview-pro.jpg)

Throughout this guide, "front" refers to the forward-facing end of Lite3. Work on a clean, flat bench and keep the removed original D435 bracket and screws in a safe place.

---

## 1. Remove the Front D435 Camera and Bracket

1. Confirm that Lite3 is powered off with no external power connected, and set it on a flat, stable workbench.
2. Turn the 2 locking screws on the front D435 camera cable connector counter-clockwise to loosen them, and unplug the cable from the camera.
3. Support the front D435 bracket, remove the 2 vertical mounting screws securing the bracket to the chassis first (red circles ① in the center photo), and lift off the bracket assembly.
4. Remove the 2 horizontal screws on the back of the bracket (blue circles ② in the center photo) to detach the D435 camera, and store the original bracket and screws safely (the 2 original camera screws will be reused in Section 2).

![Loosen Locking Screws Counter-Clockwise and Unplug Front D435 Camera Cable](../assets/assembly/d435-cable-unplug-en.jpg) ![Remove Front D435 Camera Bracket and Camera](../assets/assembly/d435-front-before-removal-en.jpg) ![Removed D435 Camera, Screws, and Original Bracket](../assets/assembly/d435-removed-with-bracket.jpg)

---

## 2. Mount the D435 Camera onto the Arm Base

Relocate the D435 camera onto the arm base on the workbench before mounting the arm onto Lite3:

1. Lay the arm base flat on the bench and locate the two D435 mounting holes on the front flange.
2. Align the D435 camera with the flange, making sure the lenses face forward and the recessed port notch is on the left.
3. Reinstall the 2 original D435 camera mounting screws removed in Section 1, starting them lightly before tightening them evenly.
4. Check the camera gently by hand to confirm it sits square with no play.

![D435 Camera and Arm Base Mounting Holes](../assets/assembly/d435-base-mounting-holes.jpg) ![Tighten D435 Camera Mounting Screws](../assets/assembly/d435-mounting-screws.jpg) ![D435 Camera Mounted on Arm Base](../assets/assembly/d435-mounted-on-base-en.jpg)

---

## 3. Remove the Smart-Bay Cover

1. Using a 2 mm hex key, turn counterclockwise as shown to remove the 4 cover screws located across three sides of the smart bay (circled in red below).
2. Set the 4 original screws aside (they will be reused in Section 6.1) and carefully lift off the cover.

![Smart-Bay Right Side Screw](../assets/assembly/smart-bay-screws-side2-en.jpg) ![Smart-Bay Rear Screws](../assets/assembly/smart-bay-screws-rear-en.jpg)
![Smart-Bay Left Side Screw](../assets/assembly/smart-bay-screws-side1-en.jpg) ![Internal Smart-Bay Mainboard with Cover Removed](../assets/assembly/smart-bay-opened-board-en.jpg)

---

## 4. Connect the Control Cable Inside the Smart Bay

1. Locate the target USB-C port on the internal smart-bay mainboard (the upper USB-C port marked by the **red square** below).
2. Plug one end of the included **USB-C to USB-C** control cable into that port.
3. Route the cable forward toward the front of the robot along the blue arrow. **Leave the smart-bay cover off for now** and proceed directly to mounting the arm base.

![Smart-Bay Mainboard USB-C Port Location and Magnified Detail](../assets/assembly/smart-bay-usbc-port-detail.jpg)

![Control Cable Connected and Routed Toward Robot Front](../assets/assembly/smart-bay-usbc-routing-en.jpg)

---

## 5. Install the Robotic Arm Base

### 5.1 Pre-Assemble the Arm Base and Wedge Block

1. Using the exploded diagram below as a guide, gather the arm base (with the D435 camera mounted), 2 × M3×16 screws, 2 × spring washers, 4 × black flat washers, and the wedge block. Verify the wedge block orientation: **the straight edge faces forward (toward the camera), and the two counterbored mounting tabs face backward with the counterbores facing up**.
2. Seat 2 black flat washers into the wedge block counterbores. Slip a **spring washer first, then a black flat washer** onto each M3×16 screw, and thread both screws down through the front holes of the arm base, the lower black flat washers, and the wedge block until the screw tips peek slightly past the bottom of the wedge block.

![Arm Base Exploded Assembly Diagram (Lite3 Pro)](../assets/assembly/base-exploded-pro-en.jpg)

### 5.2 Align and Fasten the Arm Base

1. Hold the stack together and lower the protruding screw tips into the two red-circled front mounting holes on Lite3 (the original D435 bracket holes) along the blue arrows. Check that the rear of the arm base sits flush against the smart bay and that the control cable is not trapped underneath.
2. Start both M3×16 screws lightly by turning them clockwise, confirm that the base is straight and centered, then tighten them alternately and evenly. Give the base a gentle tug to make sure it sits solid with no wobble or gap.

![Align Protruding Screws with Front Mounting Holes](../assets/assembly/base-stack-step2.jpg) ![Tighten Arm Base Front Screws Clockwise](../assets/assembly/base-mounted-on-lite3.jpg)

---

## 6. Reinstall the Smart-Bay Cover and Fasten the Rear Base

### 6.1 Route the Control Cable and Close the Smart-Bay Cover

1. Route the connected control cable neatly around the front metal standoff—never over the top of the standoff—and guide it toward the rear of the arm base.

   ![Route Control Cable Around Front Standoff Before Closing Cover](../assets/assembly/pro-smart-bay-pre-close-routing-en.jpg)

2. Lower the smart-bay cover back into place while feeding the control cable through the front cutout, checking that the cover sits flush against both the chassis and the rear of the arm base with no pinched cables or lifted edges.
3. Reinstall the 4 original smart-bay cover screws removed in Section 3 across all three sides and tighten them evenly clockwise with a 2 mm hex key.

### 6.2 Fasten the Rear Arm Base Screws

1. Take the remaining **2 × M3×16 screws** from the fastener kit, insert them into the left and right rear mounting holes of the arm base (circled in red below), align them with the front mounting holes on the smart bay, and tighten them clockwise alternately and evenly as shown.
2. Give the arm base a gentle tug to confirm that both the front and rear are secure with no wobble or gap.

![Smart-Bay Cover Closed, Control Cable Routed, and Rear Base Screws Fastened](../assets/assembly/pro-smart-bay-closed-cable-en.jpg)

---

## 7. Complete All Cable Connections

With mechanical installation finished, connect the arm control cable, 12V power cable, pre-installed wrist camera cable, and front D435 camera cable.

### 7.1 Connect the Control Cable to the Arm Driver Board

1. Dress the USB-C to USB-C control cable exiting from the front smart-bay cutout.
2. Plug the free end into the **upper** USB-C port on the arm driver board (marked by the red square below).

![Upper USB-C Port on Arm Driver Board](../assets/assembly/arm-board-usbc-port-en.jpg) ![Control Cable Plugged into Arm Driver Board](../assets/assembly/arm-board-usbc-connected-en.jpg)

### 7.2 Connect the 12V Arm Power Cable

1. Confirm that Lite3 is still powered off.
2. Plug the **XT30 connector** of the power cable into the center **12V** power port on the side of the smart bay (red square on the left, ① on the right).
3. Plug the **DC barrel connector** into the power input jack at the top of the arm driver board (② on the right).
4. Check that both plugs are fully seated and that the cable clears all arm joints and leg linkages throughout their full range of motion.
5. Check the power slide switch at the top of the arm driver board (immediately to the right of the DC power jack) and confirm it is slid right to the **`ON`** position (highlighted below). If left in `OFF`, the driver board will still power on over USB 5V while the servos have no 12V power, causing the host to report a hardware fault (`HARDWARE_FAULT` / `firmware startup fault`) and preventing the arm from moving.

![Lite3 Center 12V Power Port Close-Up](../assets/assembly/pro-power-12v-port-en.jpg) ![12V Power Cable Connected Between Center 12V Port and Arm Power Jack](../assets/assembly/pro-power-cable-connected-en.jpg)

![Confirm Arm Driver Board Power Switch Is Slid Right to ON](../assets/assembly/arm-power-switch-on-en.jpg)

> **Caution**: On some Lite3 production batches, the printed voltage labels on the power output ports may be reversed relative to actual output voltages. Always measure with a multimeter before connecting anything to the 5V or 24V ports.

### 7.3 Connect the Wrist Camera Cable

The wrist-mounted Orbbec depth camera and its camera-side cable are factory-installed; only the host-side USB connector needs to be plugged in:

1. Route the USB cable neatly along the arm with enough slack for full joint travel so it cannot snag or pull tight.
2. Plug the USB connector into the **USB 3.0** port on the side of the smart bay (red square below).

![Pre-Installed Wrist Camera Cable Connected to Smart-Bay USB 3.0 Port](../assets/assembly/camera-usb-lite3-en.jpg)

### 7.4 Reconnect the Front D435 Camera Cable

Plug the front D435 camera cable (unplugged in Section 1) back into the left-side port of the D435 camera and turn both locking screws clockwise to tighten and secure the connector firmly.

![Reconnect and Lock Front D435 Camera Cable](../assets/assembly/d435-cable-reconnected-en.jpg)

---

## Pre-Power Checklist

Check each item before turning on power:

- [ ] The front D435 camera is mounted securely on the arm base and its cable is plugged back in.
- [ ] The front M3×16 screws, spring washers, black flat washers, arm base, and wedge block are stacked in order, and both front M3×16 screws and the 2 rear M3×16 base screws are tight with no play.
- [ ] The smart-bay cover is fastened flat, and the USB-C control cable exits cleanly through the front cutout without pinching.
- [ ] The control cable is firmly plugged into the upper USB-C port on the arm driver board.
- [ ] The wrist-mounted Orbbec Astra Stereo S U3 camera is secure, its USB cable is plugged into the smart-bay USB 3.0 port, and the cable clears all arm motion.
- [ ] The XT30-to-DC power cable is firmly seated in both the center 12V port on the smart bay and the arm driver board power jack, and the driver board power switch is slid right to **ON**.

Next, follow the [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md) to install the host software, start services, and run the initial functional check.

---

## Appendix: Wrist Camera Maintenance and Replacement

- Lite3-XH Mantis ships with the Orbbec Astra Stereo S U3 depth camera, bracket, and USB cable pre-installed—ready to use out of the box with no camera assembly needed.
- If the wrist camera bracket is removed for service or swapped for another compatible camera, verify that all fasteners are tight, lenses are clean, and the USB cable clears every joint position. Re-check configuration and hand-eye calibration per [Mantis-Arm-Software-Installation-and-User-Guide.md](Mantis-Arm-Software-Installation-and-User-Guide.md) before resuming one-click grasping.
