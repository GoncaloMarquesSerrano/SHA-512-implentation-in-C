# SHA-512 from Scratch
### Implemented in C · Single file

A ground-up implementation of the SHA-512 cryptographic hash function in C, written to understand what actually happens when you hash data. No libraries, just bitwise operations and the SHA-2 specification.

---

## What this is

SHA-512 is a cryptographic hash function that takes an input of any length and produces a fixed 512-bit (64-byte) digest. The same input always produces the same output, but it is computationally infeasible to reverse the process or find two inputs that produce the same hash.

```
SHA-512("hello") → 9b71d224bd62f3785d96d46ad3ea3d73...
SHA-512("hellp") → completely different 128-character hex string
```

One character changed, completely different output. This is the avalanche effect.

---

## The algorithm

SHA-512 processes data in three stages.

### 1. Padding
The message is padded so its length is a multiple of 1024 bits (128 bytes). The padding scheme is:

```
original message
+ 0x80 byte
+ zero bytes
+ 128-bit big-endian representation of the original message length in bits
```

This ensures the last block is always complete and unambiguous.

### 2. Message schedule
Each 1024-bit block is expanded into 80 64-bit words using two mixing functions:

```
σ0(x) = ROTR(x, 1)  ^ ROTR(x, 8)  ^ SHR(x, 7)
σ1(x) = ROTR(x, 19) ^ ROTR(x, 61) ^ SHR(x, 6)

W[i] = σ1(W[i-2]) + W[i-7] + σ0(W[i-15]) + W[i-16]
```

`ROTR` is a bitwise right rotation — bits that fall off the right end reappear on the left.

### 3. Compression
The heart of SHA-512. Eight 64-bit working variables (`a` through `h`) are initialised from the current hash state and mixed through 80 rounds:

```
T1 = h + Σ1(e) + Ch(e,f,g) + K[i] + W[i]
T2 = Σ0(a) + Maj(a,b,c)

h=g, g=f, f=e, e=d+T1
d=c, c=b, b=a, a=T1+T2
```

Where:
- `Ch(x,y,z)`  = `(x & y) ^ (~x & z)` — "choose": x selects between y and z
- `Maj(x,y,z)` = `(x & y) ^ (x & z) ^ (y & z)` — "majority": output matches the majority of inputs
- `Σ0`, `Σ1`   = rotations that provide diffusion across the state

After 80 rounds, the working variables are added back to the hash state. This continues block by block until all blocks are processed.

### Constants
The 80 round constants `K[]` are the fractional parts of the cube roots of the first 80 primes. The 8 initial hash values `H[]` are the fractional parts of the square roots of the first 8 primes. This "nothing up my sleeve" construction proves the constants were not chosen maliciously.

---

## Build & run

```bash
make        # compile
make run    # compile and run
make clean  # remove build artifacts
```

**Example:**
```
Message to hash: abc
ddaf35a193617aba cc417349ae204131 12e6fa4e89a97ea2 0a9eeee64b55d39a
2192992a274fc1a8 36ba3c23a3feebbd 454d4423643ce80e 2a9ac94fa54ca49f
```

Verify against the reference:
```bash
echo -n "abc" | sha512sum
```

---

## Implementation notes

**Single file** — the entire implementation lives in `sha-512.c`. Unlike a production library there is no API surface to design, so splitting into modules would add structure without adding clarity.

**Macros for bitwise operations** — `ROTR`, `Ch`, `Maj`, `Sigma0`, `Sigma1`, `littleSigma0`, `littleSigma1` are defined as macros. They are called in tight loops and this avoids function call overhead while keeping the compression round readable.

**Big-endian encoding** — SHA-512 is defined over big-endian words. The padding and block parsing handle byte order explicitly, which is why the implementation works correctly on little-endian x86 machines.

---

## Limitations

- Processes string input only — does not support hashing arbitrary binary files
- Input capped at 1023 characters (stack buffer in `main`)
- Not hardened against side-channel attacks
- For learning purposes only

---

## What I learned

- How padding schemes make block ciphers length-independent
- Bitwise rotation (`ROTR`) and why it provides better diffusion than shifts
- The structure of Merkle-Damgård construction
- Why the constants are derived from square and cube roots
- Big-endian vs little-endian byte order in practice
- The avalanche effect — how a single bit change propagates through the entire state

---

*Implemented from the SHA-2 specification as a learning exercise.* SHA-512-implentation-in-C
