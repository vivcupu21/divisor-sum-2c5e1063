# 128 Big Numbers Divisor Sum: Fastest Python

[![make.fun](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=divisor-sum-2c5e1063)
[![rank](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/vivcupu21/divisor-sum-2c5e1063/rank.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=divisor-sum-2c5e1063)
[![reward](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/vivcupu21/divisor-sum-2c5e1063/reward.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=divisor-sum-2c5e1063)

`main.py` reads up to 128 integers below 2^62 and writes each one's
sum of positive divisors. Small factors are trial-divided, primality
uses deterministic Miller-Rabin for 64-bit integers, hard composites
are split with Pollard-Brent (restarting with a new constant when a
cycle closes without a factor), and sigma is multiplied out from the
prime factorization. Standard library only.
