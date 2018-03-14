## Logical Decomposition

[[/images/UML/Decompositions/Composite/Composite.png|System Decomposition]]

### Packages ###
[[/images/UML/ArchViews/Framework.png|Framework]]

Our project has two primary subsystems: the generation component and the recording component.

### Generation Controller

The generation controller has the following child components:
* Random Number Generator Seed
 > Unity's random number generator is seeded before activating the other generation algorithms to ensure consistent, reproducible results.
* Terrain
 > The terrain object which the cities will be placed on. This can either be created beforehand using Unity's tools or at runtime using a Terrain Generation Algorithm.
* Terrain Generation Algorithm
 > The algorithm responsible for generating terrain. 
* City Generation Algorithm
 > The algorithm responsible for procedurally generating the cityscape. This is what will determine which GameObjects are spawned where as well as the city's road layouts.
[[/images/UML/Decompositions/GenerationControllerComp.png]]
[[/images/UML/Decompositions/Generators/GenerationController-Decomp.png|Generation Controller Decomposition]]

### Recording Component
 
 The recording component has the following child components:
 * Camera 1
 * Target Sequence 1
 * Camera 1
 * Target Sequence 1

 Each target sequence is identical in the number of targets (focal points).
 The duration for each sequence is also shared.

 [[/images/UML/Decompositions/Recording.png|Recording Decomposition]]

