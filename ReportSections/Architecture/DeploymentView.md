### Deployment View
![System](/images/UML/Decompositions/Composite/Composite.png)

As a plugin for Unity, our project exists as a supplement to the simulation/game development process. Our plugin operates within the Unity environment as well as any packaged projects that Unity might produce.

Our generattive algorithms are all extensions of classes defined in `Framework.Generation`. Doing so allows us to combine algorithms to create a wider range of results.

Currently, external screen capturing software is required to record the produced view sequences. Alternatively, ViewTarget screen captures can be exported as PNGs. This still requires an external application to create an animation, but is useful for image comparison surveys. Further integration with Unity would be a great future extension.

The produced captures are used to evaluate our algorithms through Mechanical Turk. This feedback helps us gain a better understanding of the subjective characteristics of our algorithms. Future algorithm combination decisions can be made with this information in mind.
