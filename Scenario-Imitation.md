# Intro

This scenario is designed to allow a controller to learn how to imitate a given motion capture clip.
The clip used to imitate should have two full footsteps in it.

## Reward

The reward for this scenario consists of

1. a pose error term that weights each joint in the pose error differently.
1. a velocity error term that enchourages the controller to move at a particular velcity.
1. root_error to enchourage the root of the character to stay up (at 1m about the ground).
