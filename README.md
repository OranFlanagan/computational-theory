# Assessment Submission for computational-theory

# SHA-256 from Scratch
This repository contains an implementation of the SHA-256 hash function in
Python, following the Secure Hash Standard. `problems.ipynb` which explains each step, implements it, and tests it. The final `sha256` function is checked against Python's
`hashlib.sha256`.

## Contents

`problems.ipynb`: The notebook containing all six problems
`requirements.txt`: Python packages needed to run the notebook
`AGENTS.md`: Guidance on AI use 

## What the notebook covers

Problem 0: `Github issues`
Problem 1: `Data representations`, `np.uint32` words, `bytes` messages, big-endian reads with `">u4"`
Problem 2: `Bitwise Operations`, `Ch`, `Maj`, `Sigma0/1`, `sigma0/1`, built on `rotr` and `shr`
Problem 3: `Constants`, `primes(n)`, cube roots for the 64 round constants, square roots for the initial hash value, checked against FIPS 180-4 
Problem 4: `Padding and parsing`, The generator `block_parse(msg)`, tested at block boundaries
Problem 5: `Compression function`, Message schedule, 64 rounds, feed-forward addition
Problem 6: `Complete SHA-256`, `sha256(msg)`, tested against known digests and `hashlib`

## Testing
`Assert` statements inside the notebook, next to the code check:

- known digests from FIPS 180-4 and NIST examples,
- comparison with `hashlib.sha256` for the empty message, short ASCII strings,
  non-ASCII text, every length from 0 to 200 bytes, and a 90 KB message,
- padding layout and block counts at 0, 55, 56, 63, 64, 119 and 120 bytes.

## Limitations

This implementation is for learning. It is far slower than `hashlib`, it is not constant-time, and it should not be used for security purposes. For a 90 KB message, our version takes about 4.4 seconds, while `hashlib.sha256` takes less than a millisecond. This is because our version runs in Python, while `hashlib` uses faster, optimised C code.

## Use of AI

I went to claude.ai if I was stuck on any problems it helped me understand the problem my breaking ti down. 

