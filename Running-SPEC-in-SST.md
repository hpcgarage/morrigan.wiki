There are a few issues with running SPEC in SST:

1. Ariel does not currently support I/O redirection, which is required to run a number of the SPEC benchmarks. 

1. SPEC comes with its own run system, which is complex and performs many actions we would rather not simulate for our study, such as validation. We would rather that only the benchmark itself was simulated. 

Work on adding I/O redirection is documented in [[Ariel Redirect IO|Ariel-Redirect-IO]]. We have created a simplified interface for parsing redirect information. Work on this is documented in [[Command Parsing|Command-Parsing]]. 

To address the issue of the complex build system, we are creating a script that will extract the run commands from each SPEC benchmark. SPEC provides a `specinvoke` command that we can use to get the command information.

Our work on this so far is in [specutils/generate.py](https://github.com/hpcgarage/morrigan/blob/spec/specutils/generate.py) on the `spec` branch of morrigan. We can take the output of this command, which looks like `benchmark < in.txt > out.txt 2> err.txt` and pass it to the new Ariel interface mentioned above. 

### Plan
- [-] Complete work on command parsing interface
  - [ ] Create a PR for the official SST-core repo
- [-] Complete work on Ariel I/O redirection
  - [ ] Create a PR for the official SST-elements repo
- [ ] Run the `test` input for each of the six most representative SPECrate benchmarks as specified in [Experiments with SPEC CPU 2017: Similarity, Balance, Phase Behavior and SimPoints]( Experiments with SPEC CPU 2017: Similarity, Balance, Phase ...http://lca.ece.utexas.edu › UT_LCA_TR-180515-01)
- [ ] Profile the time spent each level of a three level cache hierarchy for one of the larger workloads (`train` or `ref`, which ever is smaller)
- [ ] Integrate Sudhanshu's phase detection code into my version of Ariel and calculate the 8-state Markov model for each phase of the programs.