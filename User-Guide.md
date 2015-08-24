BBRL is composed of three programs:
  * [**BBRL-DDS**](), used for running bayesian RL experiments.
  * [**BBRL-export**](), used for exporting your results.
  * [**BBRL-zlib**](), used for compressing/uncompressing your data.

# Compilation
The compilation of the BBRL tools requires the installation of [CMake 2.6 or above](http://www.cmake.org), which allows you to create a Makefile. From the terminal, place yourself in the BBRL root directory and execute the following commands:

```bash
cmake ./
make
```

## Dependencies
BBRL is based on `stl`, `POSIX`, `pthread` and `zlib`<sup name="text_1">[1](#footnote_1)</sup>.

The exportation tool [[user_guide:tinybrl-export|BBRL-export]] requires `gnuplot` in order to produce graphs. It can also create a report file (Latex `.pdf`) with `mklatex` ((If it is not installed, you must add the flag `--no-pdf`.)).

Besides, the implementation of some agents comes from the source code developed by [A. Guez](http://www.cs.mcgill.ca/~aguez/) and can be found at [here](https://github.com/acguez/bamcp/).

# Quick-start for dummies
At this point, if you want to ensure everything is correctly installed, you can find a complete usage example [[user_guide:faq#3. Can you give a complete example?|here]].

# Other topics
  * [[user_guide:tinybrl-dds|BBRL-DDS]]
  * [[user_guide:tinybrl-export|BBRL-export]]
  * [[user_guide:tinybrl-zlib|BBRL-zlib]]
  * [[user_guide:faq|FAQ]]

<sub><a name="footnote_1">1</a>: If `zlib` is not present on the machine, a version of `zlib` is automatically compiled and linked to BBRL. [↩](#text_1)</sub>