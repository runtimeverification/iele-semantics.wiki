Gas Model
=========

General considerations
----------------------

One change from EVM to IELE is that integers can be arbitrarily large.  Hence,
to be able to store and manipulate them, registers need to be arbitrarily large.
Therefore, the memory required for their storage might become non-neglectable;
for example, registers could effectively be used to encode sequential memory.

This motivates the following design decision:
* Track register sizes and treat register sizes as amounts of memory
  w.r.t. gas costs.

To keep close to the gas model of EVM, we will regard register memory as
stack memory, and allow 1024 * 32 bytes to be used free of charge for stack.

Since stack frames are freed upon returning from a call, memory costs for
registers will be computed w.r.t. the maximum size of the registers stack.

Moreover, since efficient allocation schemes (such as pooling) could be used to
represent register values, we can conceive a register as a structure containing
metadata about a value, including length, sign, and the location where that
value is stored.  If another value needs to be stored into the register, a
memory cell large enough to hold can be reserved, the existing location marked
as free, and the register structure updated accordingly.

### Operations with return register

The memory variation introduced by updating the register *r* with value *v*
```
  registerLoadDelta(r, v) = machineWordLength(v) - registerDataSize(r)
```

Another change brought upon by arbitrary length integers is that arithmetic
operations need to take into account the size of the operands.

### High level view of the gas model

For each operation there are two costs (for computation and memory),
similarly to the EVM gas model.
* the computation cost --- abstracting the amount of hardware computation
  required to perform the given computation.
* the memory cost --- if the operation accesses/affects memory

Additionally, we also track the variation of the total amount of memory
required store the registers in use.
* the register stack variation --- if the operation saves results to registers,
  these might need to be reallocated, increasing or reducing the
  total amount of memory required for registers.

The current amount of memory required by the register stack is maintained by
the semantics and updated using the *registerLoadDelta* function above.

The peak register stack memory is also maintained and increased whenever the
current register stack level passes the peak level.

If the peak level reaches the register memory allowance, each time it increases
the increment is considered as memory cost and gas is computed accordingly.

### Expressions

For an arithmetic operation we distinguish two variations:
* the gas cost reflecting the complexity of the computation; and
* the variation of memory due to updating the result register.

To make sure that the user has enough allowance for storing the result of the
operation, we estimate the result size (*estimatedResultSize*) and, prior to
executing, we require that there are enough resources (registry allowance,
gas/memory) to contain that size.

#### Bitwise arithmetic
* `NOT rREG wREG`
  - Computation requires all words of `wREG` to be processed, so
    ```hs
    computationCost(NOT rREG wREG) = registerSize(wREG) * wordCost
    ```
  - Size is the same as that of the input
    ```hs
    estimatedResultSize(NOT rREG wREG) = registerSize(wREG)
    ```
* `AND RREG wREG1 wREG2`
  - Computation requires pairwise AND of the registers' words so:
    ```hs
    computationCost(AND rREG wREG1 wREG2) = constBaseAnd * wordCost * m
    ```
  - Size of result is the minimum of the two (as and-ing with 0 yields 0)
    ```hs
    estimatedResultSize(AND rREG wREG1 wREG2) = m
      where m = min (registerSize wREG1) (registerSize wREG2)
    ```
* `OR RREG wREG1 wREG2`
  - Computation requires pairwise OR of the registers' words so:
    ```hs
    computationCost(OR rREG wREG1 wREG2) = constBaseOr * wordCost * m
    ```
  - Size of result is the maximum of the two
    ```hs
    estimatedResultSize(OR rREG wREG1 wREG2) = m
      where m = max (registerSize wREG1) (registerSize wREG2)
    ```
* `XOR RREG wREG1 wREG2`
  - Computation requires pairwise XOR of the registers' words so:
    ```hs
    computationCost(XOR rREG wREG1 wREG2) = constBaseXOr * wordCost * m
    ```
  - Size of result is the maximum of the two
    ```hs
    estimatedResultSize(XOR rREG wREG1 wREG2) = m
      where m = max (registerSize wREG1) (registerSize wREG2)
    ```

#### Comparison operators
* `ISZERO rREG wREG`
  - Computation requires inspecting just one bit of `wREG`:
    ```hs
    computationCost(ISZERO rREG wREG) = bitCost
    ````
  - Result size is 1
    ```hs
    estimatedResultSize(ISZERO rREG wREG) = 1
    ```
* `CMP RREG wREG1 wREG2` where `CMP` in `[LT, GT, EQ]`
  - Computation requires pairwise comparison of the registers' words so:
    ```hs
    computationCost(LT rREG wREG1 wREG2)
      | registerSize wREG1 /= registerSize wREG2 = lenCost
      | otherwise                                = constBaseLT * wordCost * m
    ```
  - Result size is 1
    ```hs
    estimatedResultSize(LT rREG wREG1 wREG2) = 1
    ```

#### Regular arithmetic
* `ADD RREG wREG1 wREG2`
  - Computation requires pairwise addition of the registers' words so:
    ```hs
    computationCost(ADD rREG wREG1 wREG2) = constBaseAdd * wordCost * m
    ```
  - Size of result is about the maximum of the two
    ```hs
    estimatedResultSize(ADD RREG wREG1 wREG2) = m + 1
      where m = max (registerSize wREG1) (registerSize wREG2)
    ```
* `SUB rREG wREG1 wREG2`
  - Subtraction has the same complexity as addition
    ```hs
    computationCost(SUB rREG wREG1 wREG2) = constBaseSub * wordCost * m
    ```
  - Size of result is about the maximum of the two
    ```hs
    estimatedResultSize(SUB rREG wREG1 wREG2) = m + 1
      where m = max (registerSize wREG1) (registerSize wREG2)
    ```
* `MUL rREG wREG1 wREG2`
  -  Multiplication complexity depends on the algorithm used.
    ```hs
    computationCost(MUL rREG wREG1 wREG2)
      | isZero wREG1
      || isZero wREG2    = 2 * bitCost
      | m < treshBaseMul = constBaseMul * wordCost * l1 * l2
      | otherwise        = constKaratsubaMul * wordCost * (3 * m ^ constKara - 2 * m)
    ```
  - Size of result is the sum of sizes of the operands, except when one of them is 0
    ```hs
    estimatedResultSize(MUL rREG wREG1 wREG2)
      | isZero wREG1 || isZero wREG2 = 0
      | otherwise = l1 + l2
      where l1 = registerSize wREG1
            l2 = registerSize wREG2
            m = max l1 l2
    ```
* `DIV rREG wREG1 wREG2`
  - if the value of `wREG2` is 0, or the second is larger than the first,
    then result is 0; otherwise, we approximate the cost to that of the
    basecase division method.
    ```hs
    computationCost(MUL rREG wREG1 wREG2)
      | isZero wREG2 = bitCost
      | l2 > l1      = lenCost
      | otherwise    = constDiv * wordCost * (l1 - l2) * l2
    ```
  - if the result is 0 its size is 1, otherwise it's about the difference
    between sizes
    ```hs
    estimatedResultSize(MUL rREG wREG1 wREG2)
      | isZero wREG2 = 1
      | l2 > l1      = 1
      | otherwise    = l1 - l2 + 1
      where l1 = registerSize wREG1
            l2 = registerSize wREG2
    ```
* `MOD rREG wREG1 wREG2`
  - The complexity of `MOD` is similar to that of `DIV`
    ```hs
    computationCost(MUL rREG wREG1 wREG2)
      | isZero wREG2 = bitCost
      | l2 > l1      = lenCost
      | otherwise    = constDiv * wordCost * (l1 - l2) * l2
    ```
  - if the result is 0 its size is 1, otherwise it's the minimum of the
    operands sizes
    ```hs
    estimatedResultSize(MUL rREG wREG1 wREG2)
      | isZero wREG2 = 1
      | otherwise    = min l1 l2
      where l1 = registerSize wREG1
            l2 = registerSize wREG2
    ```
* `EXP rREG wREG1 wREG2`
  - Exponentiation is done by repeatedly squaring `WREG1` and multiplying those
    intermediate results for the non-zero bits of `WREG2`.
    ```hs
    computationCost(EXP rREG wREG1 wREG2)
      | isZero wREG2 = bitCost
      | otherwise    = constExp * wordCost * (0.5 * l ^ constKara * (e ^ constKara - 1) + 2 * l * (e - 1)))
      where l = registerSize wREG1
            e = value wREG2
    ```
  - Size of the result is the product between the exponent and the size of the base
    ```hs
    estimatedResultSize(EXP rREG wREG1 wREG2)
      | isZero wREG2 = 1
      | otherwise    = l * e
      where l = registerSize wREG1
            e = value wREG2
    ```

#### Modular arithmetic

* `ADDMOD RREG wREG1 wREG2 wREG3`
  - Computation requires an addition possibly followed by a subtraction.
    ```hs
    computationCost(ADDMOD rREG wREG1 wREG2 wREG3) = constBaseAddMod * wordCost * (m + l3)
    ```
  - Size of result is that of the module
    ```hs
    estimatedResultSize(ADDMOD RREG wREG1 wREG2) = l3
      where m = max (registerSize wREG1) (registerSize wREG2)
            l3 = registerSize wREG3
    ```
* `MULMOD rREG wREG1 wREG2 wREG3`
  -  Multiplication is followed by a mod operation
    ```hs
    computationCost(MULMOD rREG wREG1 wREG2 wREG3)
      | isZero wREG1
      || isZero wREG2  = 2 * bitCost
      | l1 + l2 < l3   = cc
      | otherwise      = cc + constDiv * wordCost * (l1 + l2 - l3) * l2
    ```
  - Size of result is that of the module
    ```hs
    estimatedResultSize(MULMOD rREG wREG1 wREG2 wREG3)
      | isZero wREG1 || isZero wREG2 = 0
      | otherwise = l3
      where l1 = registerSize wREG1
            l2 = registerSize wREG2
            l3 = registerSize wREG3
            cc = computationCost(MUL rREG wREG1 wREG2)
            m = max l1 l2
    ```
* `EXPMOD rREG wREG1 wREG2 wREG3`
  - Exponentiation is done by repeatedly squaring `WREG1` and multiplying those
    intermediate results for the non-zero bits of `WREG2`, all modulo `WREG3`.
    ```hs
    computationCost(EXPMOD rREG wREG1 wREG2 wREG3)
      | isZero wREG2 = bitCost
      | otherwise    = constExpMod * 2 * l2 * (cc + constDiv * wordCost * l3 ^2)
      where l2 = registerSize wREG2
            l3 = registerSize wREG3
            cc = computationCost(MUL rREG wREG3 wREG3)
    ```
  - Size of the result is the product between the exponent and the size of the base
    ```hs
    estimatedResultSize(EXPMOD rREG wREG1 wREG2)
      | isZero wREG2 = 1
      | otherwise    = l * e
      where l = registerSize wREG1
            e = value wREG2
    ```
* `TWOS rREG wN wREG`
  - `TWOS` truncates `wREG` to `2^wN`
    ```hs
    computationCost(TWOS rREG wN wREG) = constTwos * wordCost * (1 + m)
    ```
  - the new size is the minimum of the two
    ```hs
    estimatedResultSize(TWOS rREG wN wREG) = m
      where lREG = registerSize wREG
            l2N  = value wN `div` machineWordSize
            m = min lREG l2N
    ```

#### SHA3
* `SHA3 rREG wMEMSTART wMEMWIDTH`
  - Computation cost is the similar as for EVM
    ```hs
    computationCost(SHA3 rREG wMEMSTART wMEMWIDTH) = constSHA3  + w * constSHA3Word
      where w = ceiling (value wMEMWIDTH * 8 / machineWordSize)
    ```
  - Result size is 256 bits
    ```hs
    estimatedResultSize(SHA3 rREG wMEMSTART wMEMWIDTH) = 256 `div` machineWordSize
    ```
  - Memory expansion is the same as for EVM

#### Byte access
* `BYTE rREG wINDEX w`
  - Getting a byte is done by a simple lookup and some word manipulation
    ```hs
    computationCost(BYTE rREG wINDEX w) = wordCost
    ```
  - The size of a byte is 1
    ```hs
    estimatedResultSize(BYTE rREG wINDEX w) = 1
    ```
 * `SIGNEXTEND rREG w0 w1`
  - Extending the sign is a nop for variable length integers
    ```hs
    computationCost(SIGNEXTEND rREG w0 w1) = 0
    ```
  - The size does not change
    ```hs
    estimatedResultSize(SIGNEXTEND rREG w0 w1) = registerSize(w0)
    ```

#### Local State
We assume that all operations interrogating the local state have complexity
*localStateCost* and their result fits a machine word.

* `LOCALOP rREG`, where `LOCALOP` in `[PC, GAS, GASPRICE, GASLIMIT, COINBASE, TIMESTAMP, NUMBER, DIFFICULTY, ADDRESS, ORIGIN, CALLER, MSIZE, CODESIZE]`
    ```hs
    computationCost(LOCALOP rREG) = localStateCost
    estimatedResultSize(LOCALOP rREG) = 1
    ```
* `CALLVALUE rREG`
    ```hs
    computationCost(CALLVALUE rREG) = localStateCost
    estimatedResultSize(CALLVALUE rREG) = callValueSize()
    ```
* `CODECOPY wMEMSTART wPGMSTART wWIDTH`
  - Computation cost is done similarly to that for EVM
    ```hs
    computationCost(CODECOPY wMEMSTART wPGMSTART wWIDTH) = memCpyCost + w * wordCpyCost
      where w = ceiling(value wWIDTH * 8 / wordSize)
    ```
  - Memory expansion is the same as for EVM
* `BLOCKHASH rREG wN`
  - Computation cost is the same as for other local state ops; result size is *blockHashSize*
    ```hs
    computationCost(CALLVALUE rREG) = localStateCost
    estimatedResultSize(CALLVALUE rREG) = blockHashSize
    ```


Definitions
-----------

* *machineWordSize* - size in bits of a machine word
  (e.g., 32 for 32-bit architectures, 64 for 64-bit architectures)

* *machineWordLength(v) = ceil(log(MachineWordSize)(v+1))* - the minimum number
  of machine words required to represent value *v*

* *registerMetadataSize* - size in machine words required for the structure
  holding metadata information for registers
  (e.g., size, sign, pointer to location)

* *registerSize(r)* - machine words allocated for the value of register *r*
  If *r* was not previously used, *registerSize(r) = registerMetadataSize* to
  reflect that, upon allocation, that amount of memory would be additionally
  required.

* *constKara = log 3 / log 2* - the exponent of the complexity for the Karatsuba
  algorithm

* *blockHashSize* is the size in machine words of a block hash (256/machineWordSize)

* *callValueSize()* - the size in machine words of the call value
