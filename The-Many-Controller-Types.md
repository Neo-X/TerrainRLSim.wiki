# Intro

There are many types of controllers in this software.


Need to create a table out of this


| Controller name  | description | 2d | 3d | state |
|-----------------|-------------|----|----|-------|
| ct_vel         |    A controller where the actions and number of actions correspond to the number of links in the simulated controlled character. Joints are actuated by giving desired velocity targets.  |  yes  | yes   | pos(root_y + (3(rel_pos) + 4(rel_rot) + 3(rel_vel) + 3(rel ang_vel)) * number_of_links = 105   |
| ct_pd         |    A controller where the actions and number of actions correspond to the number of links in the simulated controlled character  |  yes  | yes   | pos(root_y + (3(rel_pos) + 4(rel_rot) + 3(rel_vel) + 3(rel ang_vel)) * number_of_links = 105   |
| ct_pd_phase         |    A controller where the actions and number of actions correspond to the number of links in the simulated controlled character  |  yes  | yes   | pos(root_y + (3(rel_pos) + 4(rel_rot) + 3(rel_vel) + 3(rel ang_vel)) * number_of_links, phase(5) = 110   |
| ct_pd_phase_target         |    A controller where the actions and number of actions correspond to the number of links in the simulated controlled character  |  yes  | yes   | pos(root_y + (3(rel_pos) + 4(rel_rot) + 3(rel_vel) + 3(rel ang_vel)) * number_of_links, phase(5),end_effector_contacts(2) = 112   |
| biped3d_step         |    A controller where the actions and number of actions correspond to the number of links in the simulated controlled character  |  yes  | yes   | pos(root_y + (3(rel_pos) + 4(rel_rot) + 3(rel_vel) + 3(rel ang_vel)) * number_of_links,phase(5),end_effector_contacts(2),footstep_plan(13) = 125   |
| biped3d_sym_step         |     A controller where the actions and number of actions correspond to the number of links in the simulated controlled character. This controller assumes a symmetry in the controller and works by only learning part of the state space that would correspond to only ever taking right steps. When a left step is taking the state is mirrored across the sagittal plane.  |  yes  | yes   | pos(root_y + (3(rel_pos) + 4(rel_rot) + 3(rel_vel) + 3(rel ang_vel)) * number_of_links,,phase(3),end_effector_contacts,footstep_plan(7) = 117   |
|                 |                |    |    |     |