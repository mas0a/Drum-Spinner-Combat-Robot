---
title: "Drum Spinner Combat Robot"
github: "https://github.com/mas0a/Drum-Spinner-Combat-Robot"
description: "This is my third combat robot ever and my goal is to design a more polished and better functioning drum spinner."
created_at: "2026-12-21"
total_time: "15h 12m"
---

# December 21, 2026: Archetype Research, Component Selection, and Initial Layout
<!-- fabricate:entry 7274 -->

Today, I began researching different combat robot archetypes, component options, and compatibility between the various electrical and mechanical systems. Before beginning the CAD, I wanted to establish a rough understanding of what kind of robot I wanted to build and identify components that would work together.

Archetype Selection

I started by comparing several common combat robot configurations, considering their offensive capabilities, mechanical complexity, and potential competitiveness.

After researching the different options, I ultimately decided to pursue a drum spinner design. My previous robot used a more conservative approach, and I wanted to experiment with a more aggressive weapon system that could give me a competitive advantage.

Component Research and Selection

I began assembling a BOM and researching individual components. I prioritized compatibility, weight, power requirements, and the availability of suitable mounting hardware.

https://docs.google.com/spreadsheets/d/1FTTjDDEf4D3G0pNAsJ7ekSbOffCydMiJ8FFP0GIBOkM/edit?gid=0#gid=0

Drivetrain

2x Tangent Drive 1406 Antweight Motors: I selected these as the primary drive motors. Using two independent brushless motors allows for differential steering, giving the robot good maneuverability without requiring a complicated steering mechanism.

AM32 Dual Brushless Drive ESC: This controller allows me to operate both drive motors through one unit. This simplifies the electrical layout, reduces wiring complexity, and keeps the drivetrain electronics relatively compact.

GET.A.GRIP Wheels: Traction is particularly important for a drum spinner because the robot needs to maintain control while pushing opponents and recovering from impacts. These wheels should help transfer the drivetrain's power to the ground. I also happen to have these on hand.

GET.A.GRIP 4mm Hubs: These are paired with the wheel I already have.

Weapon System

Repeat 2822 Mk3 1800Kv Brushless Motor: I selected this motor to power the drum weapon. Its brushless design provides a compact way to deliver the rotational power needed for an active spinning weapon.

35A BLHeli_S Ant Spinner ESC: This will independently control the weapon motor. Separating the weapon and drivetrain controllers allows me to tune their operation independently and dedicate the appropriate controller to each system.

Electrical System and Safety

3S 380mAh LiHV Batteries: I selected this battery configuration to provide power to both the weapon and drivetrain. The 3S configuration is intended to provide the voltage needed by the selected brushless systems, while the 380mAh capacity helps keep the battery relatively compact.

VIFLY ShortSaver V2: This is a smart smoke stopper that will help protect the electronics during initial power-up and troubleshooting by limiting the risk of damage from electrical faults.

Repeat Screw Switch: This provides a convenient way to disconnect power from the robot.

Power Key: This will serve as an additional power isolation and safety component, allowing the robot to be safely disabled.

RadioMaster R84 V2 Receiver: This will receive commands from my transmitter and relay them to the motor controllers, providing wireless control of the drivetrain and weapon.

I also started checking the compatibility of these components, particularly the battery voltage, motor controllers, and brushless motors. Keeping the weapon and drivetrain on separate ESCs will give me more flexibility when tuning the robot.

### Initial Layout

After selecting the components, I started arranging them in CAD to get a better idea of how everything would fit together. I chose a relatively symmetrical layout.

This is still an early component layout rather than a finalized chassis design. The goal at this stage was to establish where the major components could fit, identify potential spacing conflicts, and create a starting point for the chassis CAD. I'll refine the positions as I develop the weapon assembly and work out the mounting details.

Next Steps

My next step is to begin developing the initial CAD model around the selected components. I will need to verify component dimensions, establish mounting points, and work out the geometry of the drum weapon before committing to the chassis design.

![](https://fabricate.hackclub-assets.com/c17e7006afbcaaa36395bafb0327bb3d028e4d0bc26a685c0a5aa46a33dfaa11/image-png/image_2026-12-21_113208405.png)
![](https://fabricate.hackclub-assets.com/57bb753e08974346f5397ce64236182454a55b131b03cd802eb1e9d5e3888807/image-png/image_2026-12-21_121842783.png)

**Total time spent: 2h 12m**

# December 21, 2026 (entry 2): Initial Chassis Sketch and Wiring Diagram
<!-- fabricate:entry 7331 -->

I worked on developing the initial chassis layout and planning out the electrical system. Using the components from my BOM, I created a CAD sketch to establish where everything would sit within the robot.

Once I had a general component arrangement, I created a wiring diagram directly around the components.  I also mapped out the receiver connections. I also accounted for the screw power key as an additional means of disconnecting power.

Having both the physical layout and wiring planned out gives me a much better starting point for the full chassis design. My next step is to turn the initial sketch into a more developed CAD model, accounting for mounting points, wire routing, component clearances, and the structure needed to support the drum spinner.

![](https://fabricate.hackclub-assets.com/2fe69ba65d357426b8bd1521602157a6b01b97176d9ecba644afcce67f7bf4b3/image-png/Wiring.png)
![](https://fabricate.hackclub-assets.com/25920991dbd343ed447e3aeeee0c35c10952a8a85d73f5b9b0aeaabead8eafc4/image-png/image_2026-12-21_213243900.png)

**Total time spent: 30m**

# December 22, 2026: Drum Design and Altered Layout
<!-- fabricate:entry 7475 -->

Today I continued developing the CAD for the robot, focusing primarily on the drum spinner and refining the overall component layout.

I worked on designing a balanced drum, paying attention to keeping the material distribution as symmetrical as possible around the rotational axis. Since the drum will be spinning at high speeds, maintaining balance is important for reducing vibration and unnecessary stress on the motor mount and surrounding chassis.

I also began working on the weapon motor mount. I started developing the mounting interface that will connect the motor to the drum assembly and provide a secure way to transfer torque. This is still an early stage of the mount.

Alongside these changes, I adjusted the robot's overall footprint slightly to better accommodate the updated drum and component arrangement. I moved and reconsidered some of the component positions to make better use of the available space while keeping the drivetrain and electronics organized.

![](https://fabricate.hackclub-assets.com/25f89d58c9d4c5fb0989fb103dc20460f62d5ef35decd57ab69bead07e6b7ffc/image-png/image_2026-12-22_223420930.png)
![](https://fabricate.hackclub-assets.com/5fcaa147fa49d5c64d595be30fe660b4d088e71d44a2a8ea3bcc98644ee7d805/image-png/Screenshot%202026-12-22%20223325.png)

**Total time spent: 1h 30m**

# December 23, 2026: Main Chassis CAD and Component Mounting
<!-- fabricate:entry 7564 -->

Today I finished CADing the main body of the robot and completed the component mounting. With the overall footprint and drum design established, I was able to bring the individual components together into a more complete chassis model.

I finalized the mounting locations for the drive motors, weapon motor, electronics, and other major components. This involved making sure everything fit within the updated footprint while maintaining proper alignment and leaving enough room for the necessary hardware and wiring. Completing the component mounting also gives me a much clearer picture of how the robot will come together during assembly.

With the main body and component placement finished, I can move on from the internal structure to the robot's external geometry. My next step is to design the armor and front forks. These will need to protect the internal components while also helping the robot get underneath opponents and maintain control during a match.

![](https://fabricate.hackclub-assets.com/9af7da9c060f32d8f6518e43e9ad48c9ddfef44d8d4b821708c8fa2d7a11aa60/image-png/image_2026-12-23_181717441.png)
![](https://fabricate.hackclub-assets.com/73b97f5f2f626a48d09e1b89469e708782ed8c7961447d82338699219758d6a4/image-png/image_2026-12-23_181744903.png)

**Total time spent: 4h 30m**

# December 24, 2026: Armor and Fork Design
<!-- fabricate:entry 7712 -->

Today I worked on designing the robot's armor and front forks, building on the completed main chassis and component mounting.

I focused on creating armor that would protect the internal components without adding unnecessary weight or making the robot excessively large. I had to account for the existing mounting locations and chassis geometry to ensure the armor would fit properly and remain securely attached.

I also designed the front forks, which are intended to help the robot get underneath opponents and gain an advantage in pushing engagements. I paid attention to their positioning and geometry so they would sit close to the ground while still fitting within the robot's overall footprint.

With the armor and forks added, the design is becoming much closer to a complete robot.

![](https://fabricate.hackclub-assets.com/3062a56f213cc2591802bee82acfaa4510df0d8f2fd3d7b5562300cd754759c7/image-png/image_2026-12-24_203400079.png)
![](https://fabricate.hackclub-assets.com/b78e54855deeeb9e998abbc2909a954757d3e6de511465b2b4d4c8dccfdad88c/image-png/image_2026-12-24_203415790.png)

**Total time spent: 2h**

# December 25, 2026: Armor and Fork Improvements
<!-- fabricate:entry 7814 -->

Today I continued refining the drum spinner's external design, focusing on improving the armor and developing different front-end configurations.

I updated the armor to better fit the chassis and provide additional protection for the internal components. I also designed two sets of forks: a long set and a short set. Having both options gives me flexibility to experiment with different ground-game setups.

Additionally, I designed a dedicated shield to help protect the robot against horizontal spinners. Since horizontal weapons can strike the drum and underside of the robot, where weak.

![](https://fabricate.hackclub-assets.com/2d6248706a6456a35d7c00d8c3b194826cb3b3aff765b9a866479b30a799e340/image-png/image_2026-12-25_184127375.png)
![](https://fabricate.hackclub-assets.com/aab05593a53fa7033498216502a074d1e1cfcc4533fe5685bc252c70ebeeb6b3/image-png/image_2026-12-25_184143081.png)
![](https://fabricate.hackclub-assets.com/a9748110d06752e2091e2c7c8decbf88a275d0f46d4e226de1aa32cda53842da/image-png/image_2026-12-25_184158897.png)

**Total time spent: 3h**

# December 26, 2026: Shield Tolerances and Armor Refinements
<!-- fabricate:entry 7928 -->

I went back and corrected the shield's tolerances to improve how it fits against the chassis and surrounding components. I also added dedicated mounting points for the armor and lids.  I pocketed parts to remove unnecessary material and reduce weight without compromising the overall structure.

![](https://fabricate.hackclub-assets.com/2a46cec0a5011953b2470d748799ff9051fe3266fc3c83e252b13e2048fb7418/image-png/image_2026-12-26_113142024.png)
![](https://fabricate.hackclub-assets.com/406b38adeea71080b19a981cc0d36c95604cea26c6f2373c1c1a6d63fa4854f4/image-png/image_2026-12-26_113224833.png)

**Total time spent: 1h 30m**
