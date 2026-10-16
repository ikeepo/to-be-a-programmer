# CTMCP
This book brings us close to the semantic foundations of programming. Studying programming from the perspective of an operating system deepens our understanding because an OS connects programming abstractions to their physical realization. It helps explain why concepts such as processes, scheduling, memory management, and synchronization exist: they are partly responses to the constraints of physical machines.

Yet the physical computer is itself an abstraction—a tool constructed to support computation. Viewed top-down, we begin with computational purposes, identify the capabilities required to achieve them, formulate those capabilities as computational concepts, and then build languages, runtimes, operating systems, and hardware that realize them. Viewed bottom-up, physical constraints shape which realizations are practical.

Computational concepts combine under coherent semantic rules to form computation models. Each model, in turn, enables a characteristic set of programming techniques. Programs use those techniques to organize computation for particular problems. This layered reconstruction—from concepts to models, from models to techniques, and from techniques to programs—is the central structure of Concepts, Techniques, and Models of Computer Programming.

# Hierarchy

- **CTMCP:** What concepts can be used to organize computation?

- **SICP:** How can these concepts be used to construct programs and interpreters?

- **Operating systems:** How are these abstractions implemented on finite physical machines?

```shell
Computational concepts
        ↓ combined into
Computation models
        ↓ enable
Programming techniques
        ↓ organize
Algorithms and data structures
        ↓ assembled through
Architectures, libraries, and frameworks
        ↓ used to build
Applications
```
