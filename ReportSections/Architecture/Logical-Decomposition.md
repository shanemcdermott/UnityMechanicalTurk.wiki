## Logical Decomposition

### Packages ###
![Package Diagram](/images/PackageDiagram.png)

The Unity package consists of Unity’s Engine and Editor libraries. Our custom editor interfaces are extensions of Unity’s editor classes. This helps to ensure that user experiences when using our components are consistent with their experience using other Unity features.

The Framework package consists of general use utility classes, data structures, and abstract implementations of our generation subsystem. This is further organized into appropriate sub-packages. Framework.Generation defines the procedural generation subsystem necessitated by our functional requirements. The subsystem is driven by a GenerationController, which orchestrates the creation of both terrain and cities. Framework.Util contains the components of our recording system.

Algorithms contains our project-specific implementations. The City sub-package contains the city generation implementations we designed and compared. The Noise sub-package consists of three pseudorandom number generation algorithms that were externally sourced before being tweaked to work within the requirements of NoiseGenerator. The Algorithms.Util sub-package consists of any general-use scripts that depend on Algorithm classes to operate.
