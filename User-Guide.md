BBRL is composed of three programs:
  * [**BBRL-DDS**](https://github.com/mcastron/BBRL/wiki/Run-Bayesian-RL-experiments), used for running bayesian RL experiments.
  * [**BBRL-export**](https://github.com/mcastron/BBRL/wiki/Export-your-results), used for exporting your results.
  * [**BBRL-zlib**](https://github.com/mcastron/BBRL/wiki/(Un)compress-your-data), used for compressing/uncompressing your data.

# Compilation
The compilation of the BBRL tools requires the installation of [CMake 2.6 or above](http://www.cmake.org), which allows you to create a Makefile. From the terminal, place yourself in the BBRL root directory and execute the following commands:

```bash
cmake ./
make
```

## Dependencies
BBRL is based on `stl`, `POSIX`, `pthread` and `zlib`<sup>[1](#footnotes)</sup>.

The exportation tool [`BBRL-export`](https://github.com/mcastron/BBRL/wiki/Export-your-results) requires `gnuplot` in order to produce graphs. It can also create a report file (Latex `.pdf`) with `mklatex`<sup>[2](#footnotes)</sup>.

Besides, the implementation of some agents comes from the source code developed by [A. Guez](http://tinyurl.com/nbk5bte) and can be found at [here](https://github.com/acguez/bamcp/).

# Quick-start for dummies
At this point, if you want to ensure everything is correctly installed, you can find a complete usage example [here](https://github.com/mcastron/BBRL/wiki/FAQ-(User-Guide)#complete_example).

# Other topics
  * [**BBRL-DDS**](https://github.com/mcastron/BBRL/wiki/Run-Bayesian-RL-experiments), used for running bayesian RL experiments.
  * [**BBRL-export**](https://github.com/mcastron/BBRL/wiki/Export-your-results), used for exporting your results.
  * [**BBRL-zlib**](https://github.com/mcastron/BBRL/wiki/(Un)compress-your-data), used for compressing/uncompressing your data.
  * [**FAQ**](https://github.com/mcastron/BBRL/wiki/FAQ-(User-Guide))


##### <a name="footnotes"></a>
<sub>1: If `zlib` is not present on the machine, a version of `zlib` is automatically compiled and linked to BBRL.</sub>  
<sub>2: If it is not installed, you must add the flag `--no-pdf`.</sub>