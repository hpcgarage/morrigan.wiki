There are a few issues with running SPEC in SST:

1. Ariel does not currently support I/O redirection, which is required to run a number of the SPEC benchmarks. 

1. SPEC comes with its own run system, which is complex and performs many actions we would rather not simulate for our study, such as validation. We would rather that only the benchmark itself was simulated. 

Work on adding I/O redirection is documented in [[Ariel Redirect IO|Ariel-Redirect-IO]]. We have created a simplified interface for parsing redirect information. Work on this is documented in [[Command Parsing|Command-Parsing]]. 

To address the issue of the complex build system, we are creating a script that will extract the run commands from each SPEC benchmark. SPEC provides a `specinvoke` command that we can use to get the command information.

Our work on this so far is in [specutils/generate.py](https://github.com/hpcgarage/morrigan/blob/spec/specutils/generate.py) on the `spec` branch of morrigan. We can take the output of this command, which looks like `benchmark < in.txt > out.txt 2> err.txt` and pass it to the new Ariel interface mentioned above. 