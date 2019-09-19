# Intro

This controller is complex in that it works by assuming the controller is symmetric about the sagittal plane. Using this information we can double the amount of data generated for each action taken because we can reflect the state of the character across the sagittal plane. This method has been developed to help us avoid artefact in the motion that causes the controller to favour one leg over the other.

## Details

The state features of this controller include 

1. the controller pose
1. phase indicator variables
1. end-effector contact indicators
1. footstep target variables