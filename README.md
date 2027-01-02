# Humanoid robot simulation

A simulated 35 kg humanoid robot that keeps its own balance, and takes a step to catch itself when a push is too strong to stand through.

<picture><source type="image/avif" srcset="media/same-push-two-robots.avif"><img src="media/same-push-two-robots.webp" alt="Two identical simulated robots take the same push from behind. With stepping off, the robot tips over, twists and ends up on its back. With stepping on, it takes a long step, catches itself and stands back up."></picture>

*The same 200 N push from behind, about 45 pounds of force for a tenth of a second. Each robot is one continuous simulation run at normal speed. I ran this 12 times each way, six from behind and six from the front. The motion comes straight from the simulation, and the pictures are rendered in Blender.*

## Who it is for

This is for teams that build robots with legs. A humanoid that works near people will get bumped. If it falls, it can break itself or hurt someone. I am working on keeping it on its feet using only the signals a real robot would have.

## What it does today

- It stands on its own.
- It recovers from pushes to the chest from the front, back, sides and diagonals.
- It decides for itself when to step. For smaller pushes it keeps its feet in place and uses its whole body.
- It balances using only what it could sense on board: the tilt of its body, and the position and speed of its joints.
- It has 61 joints and 43 motors.

<picture><source type="image/avif" srcset="media/six-pushes.avif"><img src="media/six-pushes.webp" alt="A yellow hand pushes the simulated robot six times, one second apart, from the front, its left, the back, its right, the back right and the front again. Its eyes widen at each push. It steps to catch itself each time and ends standing, with smiling eyes."></picture>

*Six pushes, one second apart, each between 180 N and 210 N (40 to 47 pounds of force). It takes six steps and ends standing still.*

<picture><source type="image/avif" srcset="media/pulled-backward.avif"><img src="media/pulled-backward.webp" alt="The simulated robot is pulled backward for two and a half seconds. It drops into a deep stance, leans against the pull, and stands back up when it is released."></picture>

*A steady 60 N pull backward for two and a half seconds, about 13 pounds of force. It steps back, leans against the pull, and stands up again when it is released.*

<picture><source type="image/avif" srcset="media/one-foot-balance.avif"><img src="media/one-foot-balance.webp" alt="The simulated robot stands on one foot with its other knee raised. A first push does not bring the foot down. A second, harder push does, and it stays standing."></picture>

*Asked to stand on one foot, then pushed twice from its left. At 60 N it keeps the foot in the air. At 110 N it puts the foot down and stays standing.*

*These three are single runs that I picked to show its range. The repeated tests are under Measured results.*

![One recovery at seven moments, from just before the push to 1.4 seconds after it: the robot tips, strides forward, swings its arms, and stands upright again.](media/recovery-seven-moments.webp)

*One recovery from a single run, seen at seven moments: a long step, then the other foot catches up. It ends with a small correcting step. The times count from when the push lands.*

<picture><source type="image/avif" srcset="media/push-from-side.avif"><img src="media/push-from-side.webp" alt="The simulated robot is pushed from its right and recovers without moving its feet"></picture>

*A 150 N push from its right, about 34 pounds of force. It recovers without taking a step.*

[Watch the full film](media/robot-film.mp4) (14 seconds: the comparison, the step up close, the side push and standing still).

## Measured results

Measured on January 1, 2027.

<p align="center"><img src="media/push-map.webp" width="600" alt="The robot seen from above with one arrow for each of eight push directions. Front 220 N, front right 210, right 210, back right 200, back 220, back left 210, left 190, front left 150."></p>

*The robot from above. Each arrow is a push to the chest. The longer the arrow, the harder the push it recovered from every time.*

<details>
<summary>The same numbers in a table, with pounds</summary>

| Push to the chest from | Recovered every time, up to |
|---|---|
| Front | 220 N (49 lb) |
| Back | 220 N (49 lb) |
| Its left | 190 N (43 lb) |
| Its right | 210 N (47 lb) |
| Front left | 150 N (34 lb) |
| Front right | 210 N (47 lb) |
| Back left | 210 N (47 lb) |
| Back right | 200 N (45 lb) |

</details>

| Other tests | Result |
|---|---|
| 200 N from the front or back, stepping on | Recovered 12 of 12 |
| The same pushes, stepping off | Recovered 0 of 12 |
| Standing for 60 seconds | No fall, no step |

<details>
<summary>How I tested the pushes</summary>

Each push lasts a tenth of a second. I ran six trials in each direction and changed the timing, the angle and the spot on the chest. In each trial the push grew by 10 N at a time until the robot could no longer recover. The picture shows the strongest push that all six trials reached without a single failure. Recovered means it never fell and was standing still again within five seconds.

</details>

<details>
<summary>How I tested the sensors</summary>

I replaced everything a real robot could not know, such as its exact place in the room, with random values. I did this at 26 moments, 13 of them with a foot in the air. Its motor commands did not change.

</details>

## What is not finished

- It does not walk yet. It only steps to catch itself.
- It is weakest against single pushes from the front left.
- It can still fall when strong pushes come one after another, when a steady pull is stronger than the one shown here, or when it is pushed harder on one foot.
- The simulated sensors are perfect. Real ones have noise and delay, and I have not tested that yet.
- It exists only in simulation. There is no physical robot.

## How I work

I designed the system and directed AI coding agents through design, review and testing.

The source code is private. I am happy to walk through it on a call. Email me at [steadyangle@gmail.com](mailto:steadyangle@gmail.com).
