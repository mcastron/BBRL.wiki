This namespace gathers specialised classes representing the common components in Bayesian reinforcement learning for **D**iscrete state space, **D**iscrete action space and **S**ingle rewards.
* **Agent class**, represents an agent.
* **MDP class**, represents an MDP.
* **MDPDistribution class**, represents an MDP distribution.
* **Experiment class**, represents an experiment.

##### 
* **simulation namespace**, gathers a set of tool
s to perform an experiment.
* **opps namespace**, gathers a set of tools for applying the **OPPS** meta-learning scheme.

# opps namespace in details
**OPPS** stands for **O**ffline **P**rior-base Policy **S**earch.
* **UCB1 class**, an instance of **UCB1** algorithm to address _discrete_ strategy spaces
* **UCT class**, an instance of **UCT** algorithm to address _continuous_ strategy spaces

## UCB1 class
It defines the **OPPS** meta-learning scheme for a discrete and finite set of agents (**OPPS-DS**, **OPPS** for **D**iscrete strategy **S**pace). It aims to use the **UCB1** algorithm to determine which agent of the given set, in average, is the best one in a given distribution.

## UCT class
It defines the **OPPS** meta-learning scheme for a continuous set of agents (**OPPS-CS**, **OPPS** for **C**ontinuous strategy **S**pace). It aims to use the **UCT** algorithm to determine which agent of the given set, in average, is the best one in a given distribution. The agents have to be parameterised by a small<sup>[1](#footnotes)</sup> set of parameters (floating point values). For each parameter, you have to define a lower and an upper bound.

To achieve this task easily, we introduced the abstract class `AgentFactory`. If you want to address a continuous set of agents, you have to specialise `AgentFactory` appropriately. To illustrate this algorithm, we already implemented several `AgentFactory`'s, such as the `EGreedyAgentFactory`, which defines a continuous set of `e`-Greedy agents, differing only by the value of `e`.


# <a name="footnotes"></a>
<sub>1: In general, at most 7 parameters.</sub>  