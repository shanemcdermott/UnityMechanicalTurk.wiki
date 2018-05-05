This City Generation Algorithm uses Lindenmayer systems to create the road network. The system's defined grammar rewrites the axiom a variable number of times. The system translates those strings into a road network. This is done by defining the behavior of each symbol. My final L-System can be described as such: 

Axiom: FX

Angle: 90 deg

Rules: 

  X -> X+Y!F+

  Y -> -F!X-Y

Defining Symbols: 
  * X & Y - variables used to expand the system based on number of rewrites
  * F & G - move @length units in the forward direction, add new location as node in road network
  * f     - move @length units in the forward direction, does not save location (can create 'islands' in the graph)
  * '+'   - rotate the system @angle degrees
  * '-'   - rotate the system negative @angle degrees
  * [     - Push the rotation and position information onto a stack
  * ]     - Pop the last entered rotation and position information and translate back to that state
  * !     - A random symbol included to mix up the self-similarity of the system ( '-' 10%, '+'10%, do nothing 80%)

![alt text](https://github.com/shanemcdermott/UnityMechanicalTurk/blob/master/docs/lsystem.jpg)

While defining it is good, visualizing the system can help greatly. This is an example with two iterations of applying the rules. The rewriting step of the two iterations follows:

 FX -> FX+Y!F+ -> FX+Y!F++-FF!X-Y!F+

The script will only interpret the F, !, +, and - symbols so the string becomes "F+!F++-FF!-!F+"

The ! symbols are random, the three ! symbols found in our string transform the string again "F++F++-FF--F+"    
    _Note: Values will differ based on seed value_

We add a node to our road network where we start.
Beginning in the bottom-left most tile oriented north, the string tells the system to:
1. Translate forward ( 4 units to next intersection) then add node at current position
2. Turn 90 deg to the right
3. Turn 90 deg to the right
4. Translate forward then add node
5. Turn 90 deg to the right
6. Turn 90 deg to the right
7. Turn 90 deg to the left
8. Translate forward then add node
9. Translate forward then add node
10. Turn 90 deg to the left
11. Turn 90 deg to the left
12. Translate forward then add node
13. Turn 90 deg to the right