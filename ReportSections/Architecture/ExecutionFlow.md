### Execution Flow

![Composite](/images/UML/FlowChart/Composite.png)

This is a composite view of our system's execution flow. Our Generation and Recording components communicate using Unity's Event system.

![GeneratorCameraController](/images/Architecture/Concurrency-Recording.png)

`GeneratorCameraController` cycles through a provided sequences of views. This 'cycling' is performed using Coroutines. Each frame, the camera transforms are linearly interpolated between their current transform and their target transform. This creates a cinematic sweeping effect- the closer the camera gets to its target, the less it moves.

Once the view sequence has been completed, an event is fired marking the end of the current iteration. Output filenames are updated to reflect the next iteration of the sequence. The camera's associated `GenerationController` is instructed to reseed and regenerate everything. Because our project if focused on city and terrain generation, `GenerationController` first generates a new terrain using an assigned `TerrainGenerator`. All of our terrain is currently generated using  `NoiseGenerator`s. The current noise options are Simplex noise and blended octaves of Perlin noise. The generated noise values are stored into a `NoiseMap`, a wrapper for a 2-D array of floats. The array of floats is used to define terrain altitudes and inform `BiomeGenerator`'s biome assignment decisions. 

Once `TerrainGenerator` is finished, it fires an event which notifies the `GenerationController`. This notification allows `CityGenerator` to begin running. Once it has finished, it also fires an `OnGenerationComplete` event. This event lets the `GeneratorCameraController` know that it can start recording the next series of comparisons. This process repeats until the user terminates it.