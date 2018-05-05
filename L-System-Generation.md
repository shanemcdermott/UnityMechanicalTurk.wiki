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
  *   +     - rotate the system @angle degrees
  *   -     - rotate the system negative @angle degrees
  *   [     - Push the rotation and position information onto a stack
  *   ]     - Pop the last entered rotation and position information and translate back to that state
  *   !     - A random symbol included to mix up the self-similarity of the system ( '-' 10%, '+'10%, do nothing 80%)
  