# AUTO-LAB

**Take a car apart with your hands, see every part inside, and ask an AI what each part does.**

AUTO-LAB is an interactive, Iron-Man-style teardown lab for cars that runs in the web browser. Spread your hands in front of a webcam and a car explodes into its parts. Push your palm forward to x-ray it, then point at the battery pack, the engine, a brake caliper or the self-driving sensors to fly inside. An AI guide (Claude) explains any part you are looking at. The 3D car can also act as a live digital twin, with its wheels, steering, engine and motors driven over ROS.

It comes with four cars: an **electric car**, a **petrol car** with a manual gearbox, a **full hybrid**, and a **self-driving car** with a robotaxi-style sensor set.

![Self-driving car in hologram view with neural links from the sensors to the autonomy computer to the actuators](docs/av.png)

AUTO-LAB is the sister project of [HOLO-LAB](https://github.com/shridevikammar1023-jpg/holo-lab), which does the same for robots.

---

## Demo

[![AUTO-LAB demo: exploding an electric car, the battery pack, power flow and gears, the hybrid power split and the self-driving car's neural links](docs/demo.gif)](docs/demo_full.mp4)

**[▶ Watch the full walkthrough (MP4, 6 min, with voice-over)](docs/demo_full.mp4)**: why we built AUTO-LAB, and how a student, a teacher, a technician and a researcher each use it.

The recording is driven by mouse and keyboard; with a webcam, hand gestures do the same things (spread to explode, point and hold to fly in, push to x-ray).

---

## Screenshots

| | |
|---|---|
| ![Electric car partly exploded, showing the battery pack, drive unit and interior](docs/ev.png) | ![Petrol car fully exploded into engine, gearbox, body and chassis](docs/ice.png) |
| **Electric car.** Battery pack under the floor, rear drive unit, inverter, charging and thermal system. | **Petrol car, exploded.** Turbo inline-4 engine, 6-speed manual gearbox, fuel and exhaust, body and chassis. |
| ![Hybrid car in hologram view with neural links](docs/hybrid.png) | ![Rear wheel corner taken apart, every part numbered](docs/part.png) |
| **Hybrid in hologram view.** Power-split transaxle with two motor-generators, power control unit and hybrid battery, with signal paths shown. | **Fly into any assembly.** A wheel corner: tyre, alloy wheel, nuts, brake disc, caliper, pads, hub bearing, ABS sensor and suspension, all numbered and explained. |
| ![Hybrid car as a live digital twin with wheel, steering, engine and motor readings](docs/twin.png) | ![Power flow through the petrol car in 3rd gear](docs/flow.png) |
| **Live digital twin.** Ten joints streamed live: four wheels, Ackermann steering, the steering wheel, the engine and both motor-generators, from the simulator or a real vehicle over ROS. | **Power flow and gears.** Follow the power from the fuel tank to the wheels; in 3rd gear: 1.32 : 1 × final drive 4.06, about 70 km/h at 3 000 rpm. |

---

## Why we built it

A modern car is one of the most complex machines most people own, yet its inside is almost invisible. Students and trainees learn it from diagrams, videos and the occasional cut-away engine. Electric and hybrid cars add high-voltage systems that beginners should not open, and self-driving cars add sensors and computers that are hard to picture at all.

AUTO-LAB makes that inside visible and hands-on:

- **Safe and free to explore:** take apart a high-voltage battery or a running engine as often as you like, with nothing to break and no workshop needed.
- **Compare the drivetrains side by side:** see exactly what an electric car has that a petrol car doesn't, and what a hybrid shares with both.
- **Natural interaction:** hand gestures and voice instead of menus, much closer to handling a real object.
- **Connected to real vehicles:** the same model can mirror wheel, steering and motor states over ROS, so theory and hardware meet on one screen.
- **Measured learning:** built-in training activities and user-study logging make it usable for teaching and for education research.

## Who it is for

| Audience | How they use it |
|---|---|
| **Students** (automotive, mechanical, electrical, mechatronics) | See how each drivetrain is built and test themselves with the quiz, fault hunt and rebuild activities. |
| **Teachers and trainers** | Run a live class where every student's screen follows the instructor, then print a report of each session. |
| **Technician and EV training** | Learn the parts of EVs and hybrids, including high-voltage components, and practise diagnosing faults before working on a real car. |
| **Autonomous-driving and ROS developers** | See a car's sensors, compute and actuators in one model, or load their own vehicle (URDF or CAD) as a live digital twin driven by `/joint_states`. |
| **Education researchers** | Compare gesture, mouse and video learning conditions using the built-in event logging and System Usability Scale (SUS) survey. |
| **Car buyers, outreach and exhibitions** | A hands-free, high-impact way to explain what is really different inside an electric, hybrid or self-driving car. |

## Features

**Explore**
- Four detailed cars, each with a numbered parts list (bill of materials) of 165 to 210 parts:
  - **Electric car:** lithium-ion pack with modules and battery management, rear drive unit (permanent-magnet motor, silicon-carbide inverter, reduction gear), onboard charger and CCS2 port, heat pump.
  - **Petrol car:** turbocharged inline-4 with pistons, crankshaft, camshafts, valves, injectors and spark plugs; 6-speed manual gearbox with every gear shown separately (1st to 6th, reverse and the reverse idler), synchronisers, shift forks and the full clutch; oil system, thermostat, intercooler and accessory belt; fuel system, catalytic converter and particulate filter; engine control unit and sensors.
  - **Hybrid car:** Atkinson-cycle engine with a power-split e-CVT (planetary gear, MG1, MG2), power control unit and hybrid battery.
  - **Self-driving car:** roof LiDAR, eight cameras, front and corner radars, ultrasonic sensors, GNSS and the autonomy computer, with redundant steer-by-wire and brake-by-wire.
  - Shared by all four: body and crash structure, doors, MacPherson and multilink suspension, electric power steering, ABS/ESC brakes, airbags, interior, electrics and cooling.
- Hand-gesture control in the browser (MediaPipe), with mouse and keyboard as a fallback.
- Exploded view, x-ray and fly-in focus on any assembly, in hologram or realistic rendering.
- **Neural links** view showing signal paths: sensors → control units → actuators.
- **Power flow** (key **G**): a glowing path that follows the energy step by step, with an explanation for each step: battery → inverter → motor → gears → wheels, regenerative braking and charging for the EV; fuel and air → combustion → clutch → gearbox → wheels, the exhaust path and the cooling and oil circuits for the petrol car; the power-split modes of the hybrid; and sense → plan → act for the self-driving car.
- **Gear selector** for the petrol car: pick N, 1-6 or R to see which gears mesh, the tooth counts, the ratio and the road speed at 3 000 rpm.

**AI**
- **Ask AI:** ask by text or voice about any part; answers can be read aloud.
- **Photo AI:** photograph a car, an engine bay or any machine; Claude identifies it, labels the visible parts on the photo and lists what is probably inside.
- **JARVIS voice mode:** hands-free commands ("explode", "show the battery", "switch to the hybrid car", "start the twin") and spoken questions.

**Digital twin and your own models**
- **Live digital twin:** mirrors the car's wheels, steering, steering wheel, engine crankshaft and electric motors from a ROS `sensor_msgs/JointState` topic via rosbridge, from a built-in driving simulator, or from manual sliders. Working parts glow with load.
- **URDF loader:** load a ROS vehicle package (STL / DAE / OBJ / GLB meshes); its joints work with the live twin.
- **CAD loader:** drop a `.glb`, `.gltf`, `.stl` or `.obj` file and take it apart.

**Teach and train**
- **Quiz:** find named parts and part categories against the clock.
- **Fault hunt:** one wheel, steering or drive joint is given a hidden fault (dragging brake or hot motor, seized part, faulty speed or angle sensor, lost CAN bus signal, worn steering joint); find it, name it and learn the real-world fix.
- **Rebuild:** put an assembly back together in the correct order (inner parts, then casings, then fasteners).
- **Class mode:** an instructor shares a 5-letter code; students' views follow live, with broadcast messages.
- **AR mode:** place the car in the room with WebXR (ARCore Android phones, Meta Quest).
- **Report:** a printable / PDF summary with a screenshot, bill of materials, training scores, AI questions and answers, and study results.

**Research**
- Session logging (parts opened, gestures, AI questions, quiz, fault and rebuild results) with CSV export, and the System Usability Scale survey.

## Getting the code

The source code is private. This repository is a showcase: it shows what AUTO-LAB does through screenshots.

For a live demo, a collaboration or access to the code, contact me through my GitHub profile: [@shridevikammar1023-jpg](https://github.com/shridevikammar1023-jpg).

## Built with

Three.js · MediaPipe Hand Landmarker · WebXR · Web Speech API · Flask · Anthropic Claude API · ROS 2 / rosbridge

## Notes

- The built-in cars are representative layouts made for teaching. They are not a specific make or model, manufacturer CAD or official specifications.
- High-voltage parts of electric and hybrid cars (orange cables) are dangerous. AUTO-LAB is for learning; work on a real vehicle only with proper training and equipment.
- AI answers and Photo AI labels can be wrong; positions on photos are approximate.
- AR needs a WebXR-capable device (Chrome on an ARCore Android phone, or the Meta Quest browser). iPhone Safari does not support WebXR AR.

## License

© 2026 Shridevi Kammar. All rights reserved. The screenshots and descriptions in this repository may not be copied, reused or used to train machine-learning models without written permission. See [LICENSE](LICENSE).
