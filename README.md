# Resume

Latest resume available [here](./files/resume.pdf).

# Honours Thesis
## Detection of Cryptographic Properties Through Binary Fuzzing
### Abstract

Fuzz testing is a well established technique for bug detection in software. While fuzzing
has been utilised for detection of cryptography-specific bugs, existing literature has not
applied fuzz testing to binary-only cryptography targets, instead using symbolic and
static analysis techniques limited to specific program inputs.
Three designs for PeARCrypt, a new framework for detecting logical bugs in binary
and closed-source targets focusing on cryptographic library code are presented, and
their performance is evaluated. The three designs and their key contributions are as
follows:

* PeARRand: Detection and quality analysis of buffers containing random mem-
ory buffers in binaries, allowed location of unexpected cryptographic code, and
identifying weak encryption.
* PeARDiffusion: Multi-run analysis of binary targets, allowed detection of weak
diffusion properties or reused secrets.
* PeARDifferential: Differential analysis of multiple binary programs, which de-
tected discrepancies between cryptographic library implementations.

These frameworks provide both default detection techniques, as well as an flexible inter-
face to customise detection behaviour to test specific behaviour in a known binary.
This project builds off the Performant AFL Rewriter (PeAR) static binary instrumenta-
tion framework to inject additional cryptography-specific logical checks while maintain
compatibility with the AFL++ fuzzer.
We benchmarked our designs against real world cryptography libraries such as OpenSSL
and WolfSSL via the Cryptofuzz harness, to provide realistic demonstrations of the
execution time, code coverage, and bug finding impact of our designs.
Our new detection methodology was able to successfully identify both injected bugs in
small programs as well as cryptographic behaviour in representative, large-scale bench-
marks. We are able to perform diffusion testing with only 9.1% reduction in performance
compared to binary fizzing without repeated inputs, and differential testing with only a
8.1% reduction in execution speed compared to similar source code implementations.

Full thesis available [here](./files/honours-thesis.pdf).

