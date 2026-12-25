# C++ practice programs

A collection of independent C++ exercises. Start with terminal output, then follow how a loop changes its result on each pass.

![First program → Loop practice](docs/workflow.svg)

## Run locally

Use a C++ compiler such as GCC and a Bash shell. Compile one exercise at a time because the examples define their own entry points.

```bash
git clone https://github.com/Sam4d/cpprepo.git
cd cpprepo
g++ -std=c++17 -Wall tutorial1.cpp -o greeting
./greeting
g++ -std=c++17 -Wall tutorial10.cpp -o table
./table | head -n 5
```

[The first program](tutorial1.cpp) prints `Hello World!`. [The loop example](tutorial10.cpp) starts at two and prints multiples of six. The first line is `6*2=12`. The preview stops after five lines because the loop continues to 100,000.

These are individual learning exercises. Some files contain scratch work or commented alternatives.
