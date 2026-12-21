---
title: "Drum Spinner Combat Robot"
github: "https://github.com/mas0a/Drum-Spinner-Combat-Robot"
description: "This is my third combat robot ever and my goal is to design a more polished and better functioning drum spinner."
created_at: "2026-12-21"
total_time: "2h 12m"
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
