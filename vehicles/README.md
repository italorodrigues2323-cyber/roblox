# Vehicle and racing system snapshot

Captured from Roblox Studio place **Place2** on 2026-12-28.

## Controls

- Enter or exit: **E**
- Accelerate/reverse: **W/S** or arrow keys
- Steering: **A/D** or arrow keys
- Handbrake: **Space**
- Nitro: **Left Shift**
- Camera: **C**
- Mobile: touch gas/brake, wheel, nitro, handbrake, exit, and camera controls. Gamepad bindings are separate attributes in `Car.Inputs`.

## How the vehicle works

The template is `ReplicatedStorage.Car`. A kiosk clones it into Workspace and replaces that player’s existing car. Sitting in the VehicleSeat starts client input, camera, speedometer, driving animation, and the per-frame controller.

The controller uses four wheel motor constraints. Their angular speed is computed from target vehicle speed and wheel radius. Front wheels steer via a PrismaticConstraint rack. Four SpringConstraints provide suspension, and four more act as anti-roll bars. The rear motors get handbrake torque. Friction switches between static and kinetic based on wheel slip. A self-righting AlignOrientation attempts to recover a flipped vehicle.

The car uses the place’s Workspace gravity (**196.2 studs/s²**) with physical constraints; there is no custom gravity setting in its car tuning. The script snapshot below contains the input, physics, effects, camera, replication, and kiosk spawning code. Geometry, UI instances, animations, and sound assets remain in Studio.

## Current tuning values

| Setting | Configured value |
|---|---:|
| Forward / reverse max speed | 70 / 30 mph |
| Acceleration / deceleration / braking | 40 / 35 / 105 |
| Nitro max speed, duration, recharge | 105 mph, 3 s, 6 s |
| Nitro acceleration | 100 |
| Steering reduction at speed | 0.3 |
| Steering rack length / responsiveness / speed | 1 / 30 / 10 |
| Front and rear suspension length | 3.8017 studs |
| Front and rear spring stiffness / damping | 6000 / 200 |
| Front and rear anti-roll stiffness / damping | 16000 / 100 |
| Front and rear camber | 2° / 2° |
| Self-right torque / responsiveness | 500000 / 10 |
| Flip recovery timer | 2 s |

## Scope and verification

This is a source/settings snapshot from Edit mode. The vehicle was not playtested during this capture, so handling feel, live suspension travel, and mobile/gamepad operation have not been newly verified. This repository copy does not contain the car model’s geometry or binary assets.
