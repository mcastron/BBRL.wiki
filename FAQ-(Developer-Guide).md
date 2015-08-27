# 1. How do I implement my own agent?
In order to help you in this task, we prepared two files:
  * [XXXAgent.cpp](https://github.com/mcastron/BBRL/blob/master/templates/XXXAgent.cpp)
  * [XXXAgent.h](https://github.com/mcastron/BBRL/blob/master/templates/XXXAgent.h)

We will perform the appropriate modifications in BBRL in order to create a new agent for the BBRL library, which will be usable in [BBRL-DDS](https://github.com/mcastron/BBRL/wiki/Run-experiments) program as well.

## Step 1 - Give a name to your agent
If you want to call your agent `YYYAgent`, replace the string `XXXAgent` by `YYYAgent` in the two files, and rename them `YYYAgent.cpp` and `YYYAgent.h`, respectively.

## Step 2 - Complete YYYAgent.cpp and YYYAgent.h
  * Implement `int getAction(int xt)`<sup>[1](#footnotes)</sup>.
  * Complete `learnOffline_aux(...)`<sup>[2](#footnotes)</sup>.
  * Complete `learnOnline(...)`<sup>[3](#footnotes)</sup>.
  * Complete `void reset()`<sup>[4](#footnotes)</sup>.
  * Complete `void freeData()`<sup>[5](#footnotes)</sup>.
  * Complete `serialize(...)` and `deserialize(...)`<sup>[6](#footnotes)</sup>.
  * Complete `checkIntegrity()`<sup>[7](#footnotes)</sup>.

## Step 3 - Insert YYYAgent in dds namespace
  * Move your files into `src/DDS/src/Agent/`.
  * in `dds.h`...
    * Write `class YYYAgent;` inside `dds` namespace<sup>[8](#footnotes)</sup>.

    ```cpp
// in 'dds.h'
...
namespace dds
{
     // =====================================================================
     //     Classes
     // =====================================================================
     ...
     class YYYAgent; // <-- here
     
     
     // =====================================================================
     //     Namespaces
     // =====================================================================
     ...
}
...
    ```

  * In `dds.cpp`...
    * Write `#include "Agent/YYYAgent.h"` on top<sup>[9](#footnotes)</sup>.
    * Write `Serializable::checkIn<YYYAgent>(&Serializable::createInstance<YYYAgent>);` inside `dds::init()` method<sup>[10](#footnotes)</sup>.

    ```cpp
// in 'dds.cpp'
...
#include "YYYAgent.h" // <-- here
...
#include "dds.h"
...
void dds::init()
{
     ...
     //     Agents
     ...
     Serializable::checkIn<YYYAgent>(                    // <-- here
               &Serializable::createInstance<YYYAgent>); // <-- here

     
     //     FVariables
     ...
}
...
    ```

  * In `DDSLib.h`...
    * Write `#include "src/Agent/YYYAgent.h";` on top.

    ```cpp
// in 'DDSLib.h'

#include "src/dds.h"
...
#include "src/Agent/YYYAgent.h" // <-- here
...
    ```

## Step 4 - Integrate YYYAgent in BBRL-DDS
  * In `Agent.cpp`...
    * Write `#include "YYYAgent.h";` on top<sup>[11](#footnotes)</sup>.

    ```cpp
// in 'Agent.cpp
#include "YYYAgent.h";
...
    ```

    * Complete `Agent::parse()`<sup>[12](#footnotes)</sup>.

    ```cpp
Agent* Agent::parse(int argc, char* argv[]) throw (parsing::ParsingException)
{     
     ...
     //   'agentFile' not provided
     catch (parsing::ParsingException& e)
     {     
          //   Get 'agent'
          ...          
          if (agentClassName == YYYAgent::toString()) // <-- here
          {                                           // <-- here
               ...                                    // <-- here
               //   Return                            // <-- here
               return new YYYAgent(...);              // <-- here
          }                                           // <-- here
     }
     
     throw parsing::ParsingException("--agent");
}
    ```

# <a name="footnotes"></a>
<sub>1: This method is called whenever the agent has to choose an action to perform, from its current state `xt`.</sub>  
<sub>2: This method is called during the offline learning phase. It allows your agent to learn from a given MDP distribution.</sub>  
<sub>3: This method is called whenever a transition is observed by the agent. It allows your agent to learn from the transition observed.</sub>  
<sub>4: This method is called right before interacting with a new MDP. Its purpose is to remove all information learned from the interaction with the previous MDP.</sub>  
<sub>5: This method is called right after reaching the horizon limit when interacting with an MDP. Its purpose is to free all useless data. During the offline learning phase, when applying the **OPPS-DS** meta-learning scheme, this method can be necessary to avoid memory overflow.</sub>  
<sub>6: Check the **[Serializable class](https://github.com/mcastron/BBRL/wiki/Serializable-class)** page for more information.</sub>  
<sub>7: This method is called whenever your agent modifies its attributes. Its purpose is to ensure your agent's attributes are still consistent. This method is only called in [debugging mode](https://github.com/mcastron/BBRL/wiki/Developer-Guide#debugging-mode).</sub>  
<sub>8: We need to specify that `YYYAgent` is part of the `dds` namespace.</sub>  
<sub>9: We cannot include `YYYAgent.h` in `dds.h` since `dds.h` is already included in `YYYAgent.h`. However, we need to know how `YYYAgent` works, which is the reason why we need to include `YYYAgent.h` in `dds.cpp`.</sub>  
<sub>10: This is necessary most of the time in order to be able to call a specific function later. `dds::init()` is the first method called by `BBRL-DDS`. For more information, check this [section](https://github.com/mcastron/BBRL/wiki/Serializable-class#optional-step-5---call-serializablecheckin-method-before-using-class-b).</sub>  
<sub>11: We cannot include `YYYAgent.h` in `Agent.h` since `Agent.h` is already included in `YYYAgent.h`. However, we need to know how `YYYAgent` works, which is the reason why we need to include `YYYAgent.h` in `Agent.cpp`.</sub>  
<sub>12: This method is called by `BBRL-DDS` in order to parse an agent from the command-line options. We defined several methods in the `utils::parsing` namespace to help you to parse `argv`. Check `utils.h` for more information.</sub>