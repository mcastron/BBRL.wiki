`BBRL-DDS` gathers all the required tools to perform bayesian RL experiments. `DDS` stands for:
  * **D**iscrete state space
  * **D**iscrete action space
  * **S**ingle reward

# Classic use
## Step 1 - Offline Learning
Firstly, we train our agents on the chosen prior distribution, which can be achieved through the following command-line options:

```bash
./BBRL-DDS --offline_learning \
                   --agent [...] \
                   --mdp_distribution [...] \
                   --output "out_agent.dat"
```

The output file `out_agent.dat` represents the agent trained offline on the prior distribution chosen. This training is mandatory for most agents.


## Step 2 - Create an experiment
Secondly, we create an experiment that consists of a set of MDPs drawn from a chosen test distribution, with a set of parameters defining it. 
This can be achieved through the following command-line options:

```bash
./BBRL-DDS --new_experiment \
                   --name [...] \
                   --mdp_distribution [...] \
                   --n_mdps [...] --n_simulations_per_mdp [...] \
                   --discount_factor [...] --horizon_limit [...] \
                   --output "out_experiment.dat"
```

The output file `out_experiment.dat` represents the experiment defined.


## Step 3 - Run an experiment
Finally, we run the agent we previously trained on the created experiment. It aims to test the agent on each MDP of the experiment with respect to the parameters previously chosen<sup>[1](#footnotes)</sup>.
This can be achieved through the following command-line options:

```bash
./BBRL-DDS --run_experiment \
                   --experiment [...] \
                   --agent [...] \
                   --n_threads [...] \
                   --output "out_results.dat" \
                   --refresh_frequency [...] --backup_frequency [...]
```

The output file `out_results.dat` represents the results of the experiment for the tested agent.

## Complete usage example
You can find a complete usage example [here](https://github.com/mcastron/BBRL/wiki/FAQ-(User-Guide)#3-can-you-give-a-complete-example).


# Other uses
## Show help
You can see the complete command-line options manual [here](https://github.com/mcastron/BBRL/blob/master/doc/command-line%20manual%20(BBRL-DDS).txt) or by using the `--help` command-line option:

```bash
./BBRL-DDS --help
```

## Create a MDP distribution

BBRL comes with six different MDP distributions. However, if you need to use other distributions, this section will help you do that.

An MDP distribution is defined by a transition and a reward function. The transition function is defined through a Dirichlet multinomial distribution, defining a [Dirichlet distribution](http://en.wikipedia.org/wiki/Dirichlet_distribution) for each state-action pair. It is parameterised by a set of weights, one per transition.

The reward function associates a reward to each transition, either constant or stochastic. In both cases, you should define the mean reward of each transition. In the stochastic case, you must specify the variance for each transition as well. At this time, a stochastic reward function is represented by Gaussian distributions.

```bash
./BBRL-DDS --mdp_distrib_generation \
                   --name [...] \
                   --short_name [...] \
                   --n_states [...] --n_actions [...] \ --ini_state [...] \
                   --transition_weights [...] \
                   --reward_type [...] \
                   --reward_means [...] \
                   --reward_variances [...] \
                   --output "out_distribution.dat"
```

## Compress your data
By adding the `--compress_output` flag, you can compress the output file. For example, if you call your output file `out.dat`, by adding this flag, `BBRL-DDS` will create the file `out.dat.zz` instead, which is a compressed version of `out.dat`.

Please note that a file is automatically detected as compressed by the system. Whenever you have to give a file as an argument, you can either use its compressed or uncompressed version.

We included a program to allow you to compress/decompress those files. See the [**(De)compress your data**](https://github.com/mcastron/BBRL/wiki/(De)compress-your-data) page.

## Save the trajectories
By adding the `--save_trajectories` flag, you can save the trajectories which have occurred during the experiment in the results file.

## Restart from a backup file
When running an experiment (`--run_experiment` flag), you will be able to create periodically a backup file by choosing a nonzero value for the `--backup_frequency` option.

`BBRL-DDS` will create a backup file called `out_results.dat.bak` (or `out_results.dat.bak.zz` if compressed) at the chosen frequency. If `BBRL-DDS` stops working for any reason (e.g.: power cut, process killed, ...), you will be able to restart from the last saved backup.

On startup, `BBRL-DDS` will search for a backup file. If it succeeds in finding it, the process will start from this file. This way, you do not need to modify the initial command.

```bash
./BBRL-DDS --run_experiment \
                   --experiment \
                        --experiment_file "exp.dat" \
                   --agent [...] \
                   --n_threads [...] \
                   --output "out_results.dat" \
                   --refresh_frequency [...] --backup_frequency [...]
```
## OPPS-DS and OPPS-CS
[OPPS-DS](http://orbi.ulg.ac.be/handle/2268/127985) and OPPS-CS<sup>[2](#footnotes)</sup> are two algorithms whose goal is to select an `Agent` in a set. During the offline phase, those algorithms will exploit the prior MDP distribution in order to find, in a given set, the `Agent` that behaves at best in average.

We designed [OPPS-DS](http://orbi.ulg.ac.be/handle/2268/127985) to address discrete sets, and we designed OPPS-CS<sup>[2](#footnotes)</sup> to address continuous sets.

### Discrete set
In order to use [OPPS-DS](http://orbi.ulg.ac.be/handle/2268/127985), you will have to build a discrete set of `Agents`. In `BBRL-DDS`, this is achieved by:
  - Generating a set of small formulas<sup>[3](#footnotes)</sup>.
  - Defining, for each formula, a `FormulaAgent`.

Consequently, in order to be able to define an `OPPSDSAgent`, you will have to provide a list of formulas. This way, the `OPPSDSAgent` will be able to build the corresponding set of `FormulaAgents`<sup>[4](#footnotes)</sup>.

### Continuous set
In order to use OPPS-CS<sup>[2](#footnotes)</sup>, you will have to define a continuous set of `Agents`. To this end, we decided to represent a set of `Agents` by an `AgentFactory`. An `AgentFactory` is a black-box which, given a set of continuous parameters, returns the corresponding `Agent`. An `AgentFactory` represents a continuous set of `Agents` parameterised by some parameters.

Therefore, you will need to specify which `AgentFactory` to use when defining an `OPPSCSAgent`.

Everything is detailed in the command-line manual (or [here](https://github.com/mcastron/BBRL/blob/master/doc/command-line%20manual%20(BBRL-DDS).txt)).

### Generate a set of formulas
If you want to use the [OPPS-DS](http://orbi.ulg.ac.be/handle/2268/127985) algorithm in `BBRL-DDS`, you will need to generate a set of formulas before running the offline learning phase. This is achieved by the following command-line options:

```bash
./BBRL-DDS --formula_set_generation \
                   --n_variables [...] --tokens [...] --max_size [...] \
                   --reduce --n_points [...] --points_range [...] \
                   --output "out_formulas.dat"
```

The output file `out_formulas.dat` represents the set of formulas generated. The `--reduce` option is optional but strongly recommended. In short, without the reduction phase, a set of formulas contains a large number of equivalent formulas, which will penalise strongly the latter offline learning phase.

## ANN-BRL
ANN-BRL<sup>[2](#footnotes)</sup> is an algorithm whose goal is to train an Artificial Neural Networks for Bayesian Reinforcement Learning. During the offline phase, this algorithm will exploit the prior MDP distribution in order to many simulations and inferred Supervised Learning samples. An ANN is then trained on those samples.

In order to use ANN-BRL<sup>[2](#footnotes)</sup>, you will have to perform simulations and generated the corresponding Supervised Learning samples<sup>[5](#footnotes)</sup>.

Consequently, in order to be able to define an `ANNAgent`, you will have to provide a set of Supervised Learning samples. This way, the `ANNAgent ` will be able to train an ANN.

Everything is detailed in the command-line manual (or [here](https://github.com/mcastron/BBRL/blob/master/doc/command-line%20manual%20(BBRL-DDS).txt)).

### Generate Supervised Learning samples
If you want to use the ANN-BRL<sup>[2](#footnotes)</sup> algorithm in `BBRL-DDS`, you will need to generate a set of Supervised Learning samples before running the offline learning phase. This is achieved by the following command-line options:

```bash
./BBRL-DDS --sl_samples_generation \
                   --n_mdps [...] --discount_factor [...] --horizon_limit [...] \
                   --experiment --experiment_file [...] \
                   --mdp_distribution [...] \
                   --output "out_sl_samples.dat"             
```

The output file `out_sl_samples.dat ` represents the set of Supervised Learning samples generated.

# <a name="footnotes"></a>
<sub>1: The number of simulations per MDP, the discount factor and the horizon limit.</sub>  
<sub>2: See note at [this page](https://github.com/mcastron/BBRL/wiki/FAQ-(User-Guide)#1-which-agents-are-implemented) for more details.</sub>  
<sub>3: See [this section](https://github.com/mcastron/BBRL/wiki/Run-experiments#generate-a-set-of-formulas) for more details.</sub>  
<sub>4: `Agents` based on formulas.</sub>    
<sub>5: See [this section](https://github.com/mcastron/BBRL/wiki/Run-experiments#generate-supervised-learning-samples) for more details.</sub>