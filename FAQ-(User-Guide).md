# 1. Which agents are implemented?
  * A random agent<sup>[1](#footnotes)</sup>.
  * An optimal agent<sup>[2](#footnotes)</sup>.
  * e-Agent<sup>[3](#footnotes)</sup>.
  * e-Greedy<sup>[4](#footnotes)</sup>.
  * Soft max<sup>[5](#footnotes)</sup>.
  * [VDBE e-Greedy](http://www.tokic.com/www/tokicm/publikationen/papers/AdaptiveEpsilonGreedyExploration.pdf)
  * [Formula-based agent](http://orbi.ulg.ac.be/handle/2268/127985)
  * [Bayes-Adaptive Monte-Carlo Planning (BAMCP)](http://www.cs.mcgill.ca/~aguez/files/guez_nips2012.pdf)<sup>[6](#footnotes)</sup>.
  * [Bayesian Forward Search Sparse Sampling (BFSSS or BFS3)](http://icaps11.icaps-conference.org/proceedings/mcts/asmuth-littman.pdf)<sup>[6](#footnotes)</sup>
  * [Smarter Best Of Sampled Set (SBOSS)](http://www.cs.mcgill.ca/~pcastr/castro_342.pdf)<sup>[6](#footnotes)</sup>
  * [Bayesian Exploration Bonus (BEB)](http://ai.stanford.edu/~ang/papers/icml09-NearBayesianExplorationPolynomialTime-full.pdf)<sup>[6](#footnotes)</sup>
  * [Offline Prior-based Policy Search for Discrete Spaces (OPPS-DS)](http://orbi.ulg.ac.be/handle/2268/127985)
  * Offline Prior-based Policy Search for Continuous Spaces (OPPS-CS)<sup>[7](#footnotes)</sup>
  * Artifical Neural Networks for Bayesian Reinforcement Learning (ANN-BRL)<sup>[8](#footnotes)</sup>

# 2. Where can I find new experiments?
We provided several distributions in `data/distributions/`. You can build new experiments by following [those instructions](https://github.com/mcastron/BBRL/wiki/Run-experiments#step-2---create-an-experiment).

# 3. Can you give a complete example?
Let us use the Uniform Generalised Chain distribution as the **prior** distribution (for training our agents offline) and the Generalised Chain distribution as the **test** distribution (for defining the experiment to use to compare the agents).

## Step 0 - Create an MDP distribution

We create the **Uniform Generalised Chain** distribution<sup>[9](#footnotes)</sup> and the **Generalised Chain** distribution<sup>[10](#footnotes)</sup>.

```bash
./BBRL-DDS --mdp_distrib_generation \
               --name "Uniform GChain distribution" \
               --short_name "UGC" \
               --n_states 5 --n_actions 3 \
               --ini_state 0 \
               --transition_weights \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
                    1 1 1 1 1 \
               --reward_type "RT_CONSTANT" \
               --reward_means \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
               --output "data/distributions/nUGC-distrib.dat"
```

Note: this distribution is already provided by BBRL in `data/distributions/UGC-distrib.dat`.


```bash
./BBRL-DDS --mdp_distrib_generation \
               --name "GChain distribution" \
               --short_name "GC" \
               --n_states 5 --n_actions 3 \
               --ini_state 0 \
               --transition_weights \
                    1 1 0 0 0 \
                    1 0 1 0 0 \
                    1 0 0 1 0 \
                    1 0 0 0 1 \
                    1 0 0 0 1 \
                    1 1 0 0 0 \
                    1 0 1 0 0 \
                    1 0 0 1 0 \
                    1 0 0 0 1 \
                    1 0 0 0 1 \
                    1 1 0 0 0 \
                    1 0 1 0 0 \
                    1 0 0 1 0 \
                    1 0 0 0 1 \
                    1 0 0 0 1 \
               --reward_type "RT_CONSTANT" \
               --reward_means \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
                    2 0 0 0 10 \
               --output "data/distributions/nGC-distrib.dat"
```

Note: this distribution is already provided by BBRL in `data/distributions/GC-distrib.dat`.

## Step 1 - Offline learning
We will use two types of agents:
  - An `e`-Greedy agent: an agent taking random decisions with a probability of `e`, and "best" decisions else, with respect to a model updated whenever a transition is observed. The offline learning phase is used to compute an initial model as the mean model of the MDP distribution used to train it.
  - A random agent: an agent taking random decisions.

The `e`-Greedy agents will be instantiated with `e = 0.1, 0.25, 0.5`.

```bash
# Random agent
./BBRL-DDS --offline_learning \
                   --agent RandomAgent \
                   --mdp_distribution "DirMultiDistribution" \
                        --mdp_distribution_file "data/distributions/nUGC-distrib.dat" \
                   --output "data/agents/random_agent.dat"

# e-Greedy agent (e = 0.1)
./BBRL-DDS --offline_learning \
                   --agent EGreedyAgent --epsilon 0.1 \
                   --mdp_distribution "DirMultiDistribution" \
                        --mdp_distribution_file "data/distributions/nUGC-distrib.dat" \
                   --output "data/agents/egreedy_agent(0.1).dat"

# e-Greedy agent (e = 0.25)
./BBRL-DDS --offline_learning \
                   --agent EGreedyAgent --epsilon 0.25 \
                   --mdp_distribution "DirMultiDistribution" \
                        --mdp_distribution_file "data/distributions/nUGC-distrib.dat" \
                   --output "data/agents/egreedy_agent(0.25).dat"

# e-Greedy agent (e = 0.5)
./BBRL-DDS --offline_learning \
                   --agent EGreedyAgent --epsilon 0.5 \
                   --mdp_distribution "DirMultiDistribution" \
                        --mdp_distribution_file "data/distributions/nUGC-distrib.dat" \
                   --output "data/agents/egreedy_agent(0.5).dat"
```

## Step 2 - Create an experiment
Now, let us create an experiment with:
  * **50** MDPs drawn from `data/distributions/nGC-distrib.dat`.
  * **1** simulation per MDP.
  * A discount factor of **0.95**.
  * A horizon limit of **250**.

```bash
./BBRL-DDS --new_experiment \
                   --name "GC Experiment" \
                   --mdp_distribution "DirMultiDistribution" \
                        --mdp_distribution_file "data/distributions/nGC-distrib.dat" \
                   --n_mdps 50 --n_simulations_per_mdp 1 \
                   --discount_factor 0.95 --horizon_limit 250 \
                   --compress_output \
                   --output "data/experiments/nGC50-exp.dat"
```

You can find more experiments in `data/experiments/`.

## Step 3 - Run an experiment
Run the experiment for each agent.

```bash
# Random agent
./BBRL-DDS --run_experiment \
                   --experiment \
                        --experiment_file "data/experiments/nGC50-exp.dat.zz" \
                   --agent RandomAgent \
                        --agent_file "data/agents/random_agent.dat" \
                   --n_threads 1 --compress_output \
                   --output "data/results/nGC50-random_agent.dat" \
                   --refresh_frequency 1 --backup_frequency 15

# e-Greedy agent (e = 0.1)
./BBRL-DDS --run_experiment \
                   --experiment \
                        --experiment_file "data/experiments/nGC50-exp.dat.zz" \
                   --agent EGreedyAgent \
                        --agent_file "data/agents/egreedy_agent(0.1).dat" \
                   --n_threads 1 --compress_output \
                   --output "data/results/nGC50-egreedy_agent(0.1).dat" \
                   --refresh_frequency 1 --backup_frequency 15

# e-Greedy agent (e = 0.25)
./BBRL-DDS --run_experiment \
                   --experiment \
                        --experiment_file "data/experiments/nGC50-exp.dat.zz" \
                   --agent EGreedyAgent \
                        --agent_file "data/agents/egreedy_agent(0.25).dat" \
                   --n_threads 1 --compress_output \
                   --output "data/results/nGC50-egreedy_agent(0.25).dat" \
                   --refresh_frequency 1 --backup_frequency 15

# e-Greedy agent (e = 0.5)
./BBRL-DDS --run_experiment \
                   --experiment \
                        --experiment_file "data/experiments/nGC50-exp.dat.zz" \
                   --agent EGreedyAgent \
                        --agent_file "data/agents/egreedy_agent(0.5).dat" \
                   --n_threads 1 --compress_output \
                   --output "data/results/nGC50-egreedy_agent(0.5).dat" \
                   --refresh_frequency 1 --backup_frequency 15
```

## Step 4 - Export your results
Finally, we export the results in a Latex report.

```bash
./BBRL-export --agent RandomAgent \
                      --agent_file "data/agents/random_agent.dat" \
                 --experiment \
                      --experiment_file "data/results/nGC50-random_agent.dat.zz" \
                 --agent EGreedyAgent \
                      --agent_file "data/agents/egreedy_agent(0.1).dat" \
                 --experiment \
                      --experiment_file "data/results/nGC50-egreedy_agent(0.1).dat.zz" \
                 --agent EGreedyAgent \
                      --agent_file "data/agents/egreedy_agent(0.25).dat" \
                 --experiment \
                      --experiment_file "data/results/nGC50-egreedy_agent(0.25).dat.zz" \
                 --agent EGreedyAgent \
                      --agent_file "data/agents/egreedy_agent(0.5).dat" \
                 --experiment \
                      --experiment_file "data/results/nGC50-egreedy_agent(0.5).dat.zz" \
```

# 4. I need to write thousands of commands! How do I do that?
In practice, BBRL’s first goal is to provide a nice analysis of different algorithms, helping you to decide which algorithm is the best to consider for a given experiment with respect to its performance and computation time. However, in case you want to test different values for each parameter, the number of commands you need to write and execute can increase very quickly.

To this end, we wrote some scripts in [Lua](http://www.lua.org/start.html) which do it for you by completing some configuration files in `scripts/lua_scripts/data/`:
  * `agents.lua`: Define your agents, their parameters, and the values to be tested.
  * `experiments_accurate.lua`: Define the experiments you want to conduct (prior distribution = test distribution).
  * `experiments_inaccurate.lua`: Define the experiments you want to conduct (prior distribution != test distribution).
  * `experiments_options.lua`: Define the general options of the experiments (backup frequency, ...).
  * `formula_sets.lua`: Define the formula sets you want to create (OPPS agents).
  * `gridComputing.lua`: Define the settings of your SLURM machine(s)<sup>[11](#footnotes)</sup>.

When each file has been completed correctly, you can launch the generation of the scripts as follows:

```bash
cd BBRL/
./scripts/make_scripts.sh [<SLURM name>]
```

You will get four different scripts in `scripts/`:
  * `0-init.sh`: Create the experiment files, and create the formulas sets required by the OPPS agents.
  * `1-ol.sh`: Create the agents and train them on the prior distribution(s).
  * `2-re.sh`: Run all the experiments.
  * `3-export.sh`: Generate the LATEX reports.

Simply run the four scripts to run your experiments:

```bash
./scripts/0-init.sh
./scripts/1-ol.sh
./scripts/2-re.sh
./scripts/3-export.sh
```

For SLURM users, the scripts `1-ol.sh` and `2-re.sh` will generate many scripts in `scripts/` (one per job), and submit them directly. If a job is still running, or has already been done, the job will not be submitted again.

# <a name="footnotes"></a>
<sub>1: An agent which makes random decisions.</sub>  
<sub>2: An agent which knows the transition function used by the actual MDP. If you want to test this agent, your experiment must be created without the `--safe_simulations` flag.</sub>  
<sub>3: An agent which makes random decisions with a probability of `e`, and follows the policy of another agent else.</sub>  
<sub>4: An agent which makes random decisions with a probability of `e`, and greedy decisions with respect to a model else.</sub>  
<sub>5: An agent which makes its decisions randomly, where the probability to draw an action is proportional to its estimated quality. The quality of an action is estimated by a model.</sub>  
<sub>6: This agent does not support multi-threading. It has been developed by A. Guez. Feel free to visit his [website](http://www.cs.mcgill.ca/~aguez/) and [repository](https://github.com/acguez/bamcp) for more information.</sub>  
<sub>7: This is an experimental algorithm, which generalises the approach used in [OPPS-DS](http://orbi.ulg.ac.be/handle/2268/127985) to continuous sets of strategies. We first define a set of continuous strategies which is parameterised by some values. Then, we define a function whose inputs are the parameters of a strategy, and whose output is the discounted sum of the returns observed when testing this strategy on an MDP drawn from the prior MDP distribution. Eventually, we use a function optimisation algorithm to optimise this function. Since the evaluations of this function are noisy (because the MDP is drawn randomly and the strategy is stochastic), we chose to use the [Sto-SOO algorithm](https://sequel.lille.inria.fr/Software/StoSOO).</sub>  
<sub>8: An agent which trains an Artificial Neural Networks for taking decisions in MDPs.</sub>  
<sub>9: This will be our **prior** distribution.</sub>  
<sub>10: This will be our **test** distribution.</sub>  
<sub>11: SLURM is a system which is suited to run many jobs through a network of different machines. You should ensure that each cluster provides the same amount of power in order to have relevant results. See [here](http://slurm.schedmd.com) for more information.</sub>