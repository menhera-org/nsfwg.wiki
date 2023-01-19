Date: 2023-01-19

## Authors

- Yuka MORI [@metastable-void](https://github.com/metastable-void)

## Requirements

Next-generation social media frameworks must be **physics-secure** as follows.

### Principles imposed by physics

A social media framework is **physics-secure** if and only if all of the folowing conditions are met:

1. It has a **quantum-safety** attribute. (Crypto not broken by quantum computers)
1. It has a **relativity-safety** attribute. (Relativistic conditions do not harm the integrity of system)

### Quantum safety

The symmetric cryptography we use in the systems will be quantum-safe.

We need to adopt quantum-safe public-key cryptography primitives.

### Relativity safety

Events are recorded by causuality of them.

Given two events on the system, namely A and B, the system returns any of the following:

- `-1` (A is before B)
- `0` (A and B are causualy independent)
- `1` (B is before A)

This is conceptually determined by a light cone. However, the speed of communication/computation is slower than the light.

Causuality is recorded by [Bloom clock](https://arxiv.org/abs/1905.13064) in a probablisitic manner.

#### No realtime 2-way communication

In deep space, RTT (round-trip time) is large. We allow communication in situations where no realtime 2-way communication is possible.
Of course, more features are available when RTT is small.