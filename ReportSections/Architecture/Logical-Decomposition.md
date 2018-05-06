## Logical Decomposition

### Packages ###
![Unity Package Diagram](/images/Architecture/Package-Diagram-1.png)

The `Unity` package consists of Unity’s `Engine` and `Editor` libraries. Our custom editor interfaces are extensions of Unity’s editor classes. This helps to ensure that user experiences when using our components are consistent with their experience using other Unity features.

![Camera Controls Package Diagram](/images/Architecture/Package-Diagram-2.png)

`CameraControls` contains the two classes that define our recording subsystem. Originally, this was designated as a subpackage within `Framework`. However, we opted to separate this functionality so that it can be easily included in projects that don't intend to include our Generation framework. 

![Generation Packages Diagram](/images/Architecture/Package-Diagram-0.png)

The `Framework` package consists of general use utility classes, data structures, and abstract implementations of our generation subsystem. This is further organized into appropriate sub-packages. `Framework.Generation` defines the procedural generation subsystem necessitated by our functional requirements. The subsystem is driven by a `GenerationController`, which orchestrates the creation of both terrain and cities. This sub-package also includes an extended version of `CameraComponent` to accomodate our iterative recording process.

`Algorithms` contains our project-specific implementations. The `Algorithms.City` sub-package contains the city generation implementations we designed and compared. The `Algorithsm.Noise` sub-package consists of three noise generation algorithms that were externally sourced before being tweaked to work within the requirements of NoiseGenerator. 

