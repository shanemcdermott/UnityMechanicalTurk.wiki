### Development View
As mentioned previously, our project follows the Entity-Component-system architectural pattern. ECSs follow the Composition over inheritance principle through the definition of two primary object types- entities and components. Every entity consists of some number of components which add supplemental behaviors or functionalities. This is a common pattern in game development as it encourages an incredible amount of game object design flexibility.

In the case of Unity, Entities are any GameObjects that exist within a scene. Unity’s Components within the ECS pattern inherit from a class called MonoBehaviour. The majority of our project’s classes inherit from MonoBehaviour. Additionally, `GenerationAlgorithm` acts as a fundamental component for our algorithms. It acts as an interface to encourage the interchangeability of algorithms. Additionally, it provides a UnityEvent called `OnGenerationComplete`. This event is fired whenever the algorithm has finished execution. This is the cornerstone of how our algorithms communicate.

![Inheritance Diagram for GenerationAlgorithm](/images/Architecture/GenAlgInheritanceDiagram.png)
