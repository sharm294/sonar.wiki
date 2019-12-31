# Sonar

## Vision

I have something in mind for what I want it to be and I'm documenting that here for discussion.

Currently (v2.0), using sonar means that you define a single module, write out all the test vectors and have it generate a SV testbench.
The C testbench generation has fallen behind on my radar since I haven't needed to use it in a while.
It should still work but I should take another look and try to bring it in line with SV.
Makefiles are used to string the command line commands together to call sonar, call the simulator etc.

1. Long term, I want to move away from needing makefiles. Instead, move towards an executable with arguments and/or config files. Then from the executable, you can give it various source files and have sonar operate on them.
2. Right now, modules need to be specified explicitly. They should be derived from the source file
3. Improve general SV testbench generation (e.g. parameterizing modules)
4. Support test generation. cocotb does this where you have factories that can generate various tests. I want to do more because my tests required guided generation. Currently, things like backpressure has to be controlled manually.
5. I want bring in code coverage
6. Add the ability to test modules together. In this way, individual modules are kind of like object files in SW. Then sonar can "link" them together, connect all the wires with the same names, and simulate the combined design. In this case,
we should use the test benches from the unit tests to derive a combined test bench to test the system.
7. Add the ability to black box modules. RTL simulation can be slow. After simulating with a RTl simulator, we can save inputs, outputs, throughput and latency. Then, this can be used to recreate simulations of larger systems or to model network delays.
8. Finally, all of these pieces lead up to multi-FPGA simulation. Using parameters from the user, we could go through different layouts and then eventually call galapagos to create the system IRL.

## Roadmap

### Phase 0

The first step is to clean up the existing repository.
This includes formatting, documenting and linting.
Sonar was originally written with Python 2.7.
Since it's approaching EOL, I need to move over to Python 3 and make sure everything still works.
We also need tests (pytest) for sonar and to establish CI and coverage.
The existing functionality is still needed but it could use refactoring.
For example, there was a time when JSON files would be written directly and so I wrote for loops etc. in JSON to let sonar create duplicated blocks of JSON text.
These kinds of things can be deprecated and removed since they aren't being used.
Coverage should help identify these dead blocks of code.

### Phase 1

TBD