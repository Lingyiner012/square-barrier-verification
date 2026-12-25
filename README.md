# Interior barriers of the unit square

This repository contains the numerical certificate and reproducibility files for the research draft *Interior barriers of the unit square have length greater than 2.3001*. The claimed bound concerns sets contained in the closed unit square. The number of connected components is unrestricted.

## Download

- [Version 1 verification archive](interior-barriers-23001-verification-v1.zip)
- [SHA-256 checksum](SHA256SUMS)

Open the archive link and choose **Download raw file**. The ZIP contains two verification programs, four common input files, reference logs and notes on integer arithmetic. The checksum refers to this ZIP file exactly as distributed.

## Reproduce

Extract the archive and change to the directory containing `reproduce.py`. To compare all included files with the internal manifest, run

```sh
python3 -I -B -u reproduce.py --files
```

To run the direct check at 23001/10000 and the projection deficit estimates, use either implementation. Run both commands to compare the two implementations.

```sh
python3 -I -B -u reproduce.py A
python3 -I -B -u reproduce.py B
```

The programs require 64-bit Python 3.10 or later with the standard library and a C++20 compiler supporting signed 128-bit integers and `-ftrapv`. The checkers build and load C++ code in a temporary directory. Each full run can take tens of minutes. See the README inside the archive for platform details, expected output and resource settings.

## Scope and provenance

The human contributor selected the problem and set the research targets. An OpenAI Codex assistant developed the mathematical argument, performed the numerical search, produced the certificate, wrote both programs and drafted the manuscript. The implementations use several different estimates and share a mathematical design and four input files. They may share errors.

The numerical checks address the certificate inequalities. The mathematical argument and its correspondence with the code require separate review. The draft has not been peer reviewed or formally verified in a proof assistant.
