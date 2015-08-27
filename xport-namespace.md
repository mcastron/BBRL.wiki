This namespace gathers tools to load the results files produced by [BBRL-DDS](https://github.com/mcastron/BBRL/wiki/Run-experiments).
Besides, it also provides several functions to filter and sort the results based on any field (mean score, offline time, name, ...).

  * **AgentData class**, represents the results of an agent loaded from a file.

  * **StrField enum**, represents a string field of an `AgentData`.
  * **DblField enum**, represents a numeric field of an `AgentData`.
  * **StrFilterCondition enum**, represents a comparator for sorting/filtering a set of `AgentData` based on a `StrField`.
  * **DblFilterCondition enum**, represents a comparator for sorting/filtering a set of `AgentData` based on a `DblField`.
