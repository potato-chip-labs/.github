# Script for Video

If the elbow fails while the arm is reaching for a cup, the goal stays the same. We want the Jetson to detect the fault and Antioch to work out whether the remaining joints can still reach the cup.

## What works today

The watchdog runs on the Jetson. It asks the local bridge for `/telemetry`. The bridge reads the servos over USB and returns each responding joint’s measured position, target and health readings. The watchdog checks them, waits 50 ms, then asks again. OpenClaw can also query the bridge.

- **The elbow stops replying.** Its current angle is unknown. In a simulated unplug test, the watchdog requested a stop and kept the five other readings.
- **The elbow replies but falls behind its target.** The watchdog can flag a tracking error when the gap lasts too long. The team still needs to measure normal motion on the physical arm to set the gap and delay. A tracking error alone doesn’t prove the elbow is locked.

## How recovery should work

1. The Jetson controller acts on the stop request. It sends Antioch the original goal, the joint readings and what is known about the fault.
2. Antioch checks whether the goal is reachable with the confirmed constraint. It returns a timed sequence of joint angles or reports that the goal is unreachable.
3. The Jetson controller checks the returned plan against the arm’s calibration, limits and current state. Once approved, it sends targets to the working servos over USB and monitors the resulting motion.

The published bridge currently reads the arm. The physical USB test, stop handler, Antioch connection and motion command path are still pending.

## Team decisions

| Item | Owner | Decision or result |
| --- | --- | --- |
| Read six real servos over USB | | |
| Measure tracking error and settling time | | |
| Agree on planner messages, coordinate frame and angle units | | |
| Connect the stop request and approve recovery motion | | |

[Bridge source](https://github.com/potato-chip-labs/so101-openclaw-bridge) · [Watchdog source](https://github.com/potato-chip-labs/so101-watchdog)
