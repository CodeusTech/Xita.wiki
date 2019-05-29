# Register Stacks

XCS's core internal structure for CPU register management is known as a **Register Stack**.  Register stacks allow the system to arbitrarily and randomly purpose CPU registers for each function.  

### Table of Contents
* [General Overview](#general-overview)
* [Functional Usage](#functional-usage)

### General Overview
Each AArch64 stack is 28 wide and includes registers *X2* -- *X30* for general integer computations.  *X0* and *X1* are combined to form XCS's **Serialization Register** on ARM chips.  

Register stacks can be randomized in two ways:
* **Static Randomization** - Register stacks are randomized at build-time
* **Dynamic Randomization** - Register stacks are randomized at run-time

### Functional Usage
A completely new register stack is allocated and created for each function.  The order of each register stack is arbitrary and randomized for each function.  In other words, two functions that are identical in functionality would have two separate, unique register stack orders.  The order of the register stack is internally managed and is never transparent to the userspace. 

If functions are dynamically randomized, register stacks' orders **are not** exposed within bytecode; this has a profound implication on a module's efficiency.  On the other hand, if functions are statically randomized, the register stacks' orders **are** exposed within bytecode, but the module will execute much faster.