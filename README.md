# Humanoid robot simulation

A simulated 35 kg humanoid robot that keeps its own balance, and takes a step to catch itself when a push is too strong to stand through.

![Two identical simulated robots take the same push from behind. With stepping off, the robot falls on its face. With stepping on, it takes a long step, catches itself and stands back up.](media/same-push-two-robots.gif)

*The same 200 N push from behind, about 45 pounds of force for a tenth of a second. Each robot is one continuous simulation run at normal speed. I ran this 12 times each way, six from behind and six from the front.*

## Who it is for

This is for teams that build robots with legs. A humanoid that works near people will get bumped. If it falls, it can break itself or hurt someone. I am working on keeping it on its feet using only the signals a real robot would have.

## What it does today

- It stands on its own.
- It recovers from pushes to the chest from the front, back, sides and diagonals.
- It decides for itself when to step. For smaller pushes it keeps its feet in place and uses its whole body.
- It balances using only what it could sense on board: the tilt of its body, and the position and speed of its joints.
- It has 61 joints and 43 motors.

![One recovery step at seven moments, from just before the push to 1.4 seconds after it: the robot tips, strides forward, swings its arms, and stands upright again.](media/one-step-seven-moments.png)

*One step from a single run, seen at seven moments. The times count from when the push lands.*

![The simulated robot is pushed from its right and recovers without moving its feet](media/push-from-side.gif)

*A 150 N push from its right, about 34 pounds of force. It recovers without taking a step.*

[Watch the full film](media/robot-film.mp4) (14 seconds: the comparison, the step up close, the side push and standing still).

## Measured results

Measured on January 1, 2027.

<p align="center"><img src="media/push-map.png" width="600" alt="The robot seen from above with one arrow for each of eight push directions. Front 220 N, front right 210, right 210, back right 200, back 220, back left 210, left 190, front left 150."></p>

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
- It is weakest against pushes from the front left.
- The simulated sensors are perfect. Real ones have noise and delay, and I have not tested that yet.
- It exists only in simulation. There is no physical robot.

## How I work

I designed the system and directed AI coding agents through design, review and testing.

The source code is private. I am happy to walk through it on a call.
