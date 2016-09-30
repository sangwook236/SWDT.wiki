### Problem Definition
##### Objective
* Move or handle target objects with various size in a region of interest using several tethered robot pairs.

##### Assumptions
* Tethered robot pairs have tethers of various lengths, which can be adjusted within their max. length
* Each tethered robot pair can handle more than one object of the same kind at the same time
* More than one tethered robot pair can handle object clusters simultaneously
* In order to handle several object simultaneously, the length of the tether of a tethered robot pair is greater than or equal to the max./min.(?) circumference of convex hulls which contain all the objects
* Interference between robots isn't considered, but interference between robots and objects is likely to be considered
* Each target object is regarded as a circle in a 2D space or a sphere in a 3D space (???)

##### Mathematical Formulation
* Objective function (for **partitioning/clustering problem + linear assignment problem**) <br/>
        ![equation 1](http://latex.codecogs.com/gif.latex?%5Cunderset%7Bf%2CP%7D%7B%5Cmathrm%7Bargmin%7D%7D%7B%5Csum_%7Bp%20%5Cin%20P%7D%7D%7Bc%28p%2Cf%28p%29%29%7D)
  * ![equation 1-1](http://latex.codecogs.com/gif.latex?T%3D%5Cleft%5C%7Bt_1%2Ct_2%2C%5Ccdots%2Ct_N%5Cright%5C%7D) : a set of tasks (target objects)
  * ![equation 1-2](http://latex.codecogs.com/gif.latex?A%3D%5Cleft%5C%7Ba_1%2Ca_2%2C%5Ccdots%2Ca_K%5Cright%5C%7D) : a set of agents (tethered robot pairs)
    * Each agent has different capability
      * Each tethered robot pair has a tether of different length
  * ![equation 1-3](http://latex.codecogs.com/gif.latex?P) : a partition of ![equation 1-6](http://latex.codecogs.com/gif.latex?T)
    * The cardinality of ![equation 1-7](http://latex.codecogs.com/gif.latex?P) may be restricted
    * If the configuration space of tasks is changed by working order and it affects the result of work, the working order or working hours should be significantly considered, especially when ![equation 1-8](http://latex.codecogs.com/gif.latex?N>K) ==> sequential assignment
  * ![equation 1-4](http://latex.codecogs.com/gif.latex?f%20%3A%20P%20%5Crightarrow%20A) : a bijective assignment function
  * ![equation 1-5](http://latex.codecogs.com/gif.latex?c%20%3A%20P%20%5Ctimes%20A%20%5Crightarrow%20%5Cmathbb%7BR%7D) : a weight function
    * Energy consumption
    * Total travel
    * Elapsed time
* Objective function (for **sequential partitioning/clustering problem + linear assignment problem**) <br/>
        ![equation 2](http://latex.codecogs.com/gif.latex?%5Cunderset%7Bf%2CP_1%2C%5Ccdots%2CP_L%7D%20%7B%5Cmathrm%7Bargmin%7D%7D%7B%5Csum_%7Bl=1%7D%5E%7BL%7D%7D%7B%5Csum_%7Bp%20%5Cin%20P_l%7D%7D%7Bc%28p%2Cf%28p%29%7D%29)
  * ![equation 2-1](http://latex.codecogs.com/gif.latex?P_l%2CP_m%5Csubseteq%20P)
  * ![equation 2-2](http://latex.codecogs.com/gif.latex?P_l%20%5Ccap%20P_m%3D%5Cvarnothing)
  * ![equation 2-3](http://latex.codecogs.com/gif.latex?%5Cbigcup_%7Bl%3D1%7D%5E%7BL%7D%20P_l%3DP)
* Constraints
  * Capabilities of agents
    * Max. tether length of tethered robot pairs
    * Max. weight or number of objects which tethered robot pairs can handle at a time
    * Max. speed of tethered robot pairs
* Type of problems
  * When ![equation 3-1](http://latex.codecogs.com/gif.latex?N>K), **sequential assignment problem** (???)
    * A task assigned to an agent is permanently removed from the task set
    * If a task is assigned to an agent, the agent will be temporarily removed from the agent set during its working hours
    * After the working hours, the agent will return to the agent set again ==> variable agent set
  * When ![equation 3-2](http://latex.codecogs.com/gif.latex?N=K), **assignment problem**
  * When ![equation 3-3](http://latex.codecogs.com/gif.latex?N<K), **optimal selection problem** (???)
    * Capabilities (e.g. work load or working hours) of agents should be considered

##### Considerations
* Check if this problem may be divided into assignment and partitioning(clustering) problems

### Methodology
* MDP/POMDP

### References
* [Assignment Problem](https://github.com/sangwook236/general-development-and-testing/wiki/Assignment-Problem)