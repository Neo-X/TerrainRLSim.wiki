# Intro

This controller has a state output that includes a one-hot vector of length 4 to indicate what part of the phase the motion is in. The rest of the state is the pose of the controller.

## Actuation types

There are a few variations of this controller that all different joint actuation methods. These include torques, target velocities, target positions and muscle activations.