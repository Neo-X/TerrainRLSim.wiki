To modify the goal for LLC from Footstep Plan to Movement Vector, new scenario, character controller, and mocap controller files were created. 

# Scenario
Files `ScenarioExpImitateMV.cpp` and `ScenarioImitateEval.cpp` were created to support movement vector. The dependency is shown in the figure below.

<img src="https://github.com/Neo-X/TerrainRLSim/assets/76809909/b1df01c6-6cb1-4a77-a494-58131b51356b" width="650" height="550">

The following features were modified or added:
- [Reward function](https://github.com/GAIDG-Lab/TerrainRLSim_MAMA/blob/cca038ac5aca9aa7a671820d1e270368c3e124dc/scenarios/ScenarioExpImitateMV.cpp#L27): goal movement vector and actual movement vector are compared [here](https://github.com/GAIDG-Lab/TerrainRLSim_MAMA/blob/cca038ac5aca9aa7a671820d1e270368c3e124dc/scenarios/ScenarioExpImitateMV.cpp#L189-L218) to calculate the error

- KinController specified as `MocapMVController` in the function [BuildKinController](https://github.com/GAIDG-Lab/TerrainRLSim_MAMA/blob/cca038ac5aca9aa7a671820d1e270368c3e124dc/scenarios/ScenarioExpImitateMV.cpp#L451C17-L451C17)

- Movement vector updated in the function [UpdateMovementVector](https://github.com/GAIDG-Lab/TerrainRLSim_MAMA/blob/cca038ac5aca9aa7a671820d1e270368c3e124dc/scenarios/ScenarioExpImitateMV.cpp#L451C17-L451C17), with function [CalcPerlinNoise](https://github.com/GAIDG-Lab/TerrainRLSim_MAMA/blob/cca038ac5aca9aa7a671820d1e270368c3e124dc/scenarios/ScenarioExpImitateMV.cpp#L613) to calculate the next movement vectors with Perlin noise

- Apply movement vector to `GeneralMVController3D` and `MocapMVController` in the function [ApplyMovementVector](https://github.com/GAIDG-Lab/TerrainRLSim_MAMA/blob/cca038ac5aca9aa7a671820d1e270368c3e124dc/scenarios/ScenarioExpImitateMV.cpp#L706)

# Character Controller
File [GeneralMVController3D](https://github.com/GAIDG-Lab/TerrainRLSim_MAMA/blob/hlc_original/sim/GeneralMVController3D.cpp) was created to support movement vector. The dependency is shown in the figure below:

![controller](https://github.com/Neo-X/TerrainRLSim/assets/76809909/5044842f-118e-4111-ab53-b49982aa5999)


The following features were modified or added:
- Change the task from footstep plan to movement vector in [eTaskParam](https://github.com/GAIDG-Lab/TerrainRLSim_MAMA/blob/cca038ac5aca9aa7a671820d1e270368c3e124dc/sim/GeneralMVController3D.h#L13C3-L13C3)

- Build a new task for state input to feed into NN in the function [BuildTaskState](https://github.com/GAIDG-Lab/TerrainRLSim_MAMA/blob/cca038ac5aca9aa7a671820d1e270368c3e124dc/sim/GeneralMVController3D.cpp#L171) 

# Mocap Controller


