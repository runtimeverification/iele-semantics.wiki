This document lists the design decisions made as part of IELE, described from the perspective of differences from EVM.

# Designed changes

## Registers

IELE is a register-based bytecode language, unlike EVM, which is a stack-based bytecode. As a result, the following alterations have been made:

* Each instruction in the bytecode takes register operands representing the arguments and result of the instruction.
* A REGISTERS instruction is added to the language. REGISTERS will raise an exception if it is not placed at program counter zero. It sets the bit width of a register operand in the bytecode. If no REGISTERS instruction exists, the bit width defaults to 5 bits.
* Because the stack no longer exists, it is no longer possible for the VM to throw an exception due to stack underflow or overflow.
* Because the stack no longer exists, the POP, DUP, SWAP, and PUSH instructions no longer exist. They are replaced with a LOADPOS, LOADNEG, and MOVE instruction. LOADPOS and LOADNEG perform the function of loading an immediate value into a register (see section on arbitrary-precision integers for more details), and MOVE copies a value from one register to another.
* Registers are divided into two categories: global registers and local registers. Global registers begin with a 1 bit, and local registers begin with a zero bit.

## Static Jumps

IELE no longer has dynamic jump instructions. They are replaced with jumps that take an immediate value as an argument, and with a call/return instruction system to allow function calls that return to the caller.

* The JUMPDEST instruction takes an immediate argument representing a 16-bit jump label.
* The JUMP and JUMPI instructions take an immediate argument representing a 16-bit jump label instead of a dynamic operand.
* A jump table is computed mapping 16-bit jump labels to the program counter of the JUMPDEST instruction which declares that label. If multiple JUMPDEST instructions have the same label, no entry is added to the jump table.
* The JUMP and JUMPI instructions jump to the program counter in the jump table for their respective jump label.
* Instead of throwing an exception if the argument of JUMP or JUMPI is not the program counter of a JUMPDEST instruction, we throw an exception if the immediate argument of the JUMP or JUMPI instruction is not in the jump table.
* We throw an exception if the label of a JUMPI instruction is not in the jump table even if the jump is not executed.

## Function Call/Return

IELE function calls take an arbitrary number of register arguments and return values instead of a memory range.

* Add a LOCALCALL instruction. LOCALCALL takes an immediate 16-bit jump label, an arbitrary number of register arguments, and an arbitrary number of register return values, and jumps to the program counter in the jump table for that jump label. It pushes the current program counter, the values of all local registers, and the register operands of the return values onto the local call stack. The arguments of the call are copied into local registers 0 to N-1 of the function being called.
* change the RETURN and REVERT instructions to take an arbitrary number of register operands. REVERT reverts the contract, but RETURN will return to the program counter on the top of the local call stack if one exists, restoring the values of local registers and copying the return values into the return value operands of the call instruction. If the local call stack is empty, it returns from the contract.
* change the CALL, CALLCODE, DELEGATECALL, and STATICCALL instructions to take an arbitrary number of register arguments and return values instead of memory ranges. The arguments are copied into local registers 0 to N-1 of the function being called. When the contract returns, the returned values are copied into the return value operands of the call instruction.
* In all cases, if a mismatch occurs between the number of arguments or return values of a function and the matching CALL or RETURN instruction, an exception occurs.
* Because it is no longer needed, we remove the CALLDATA* instructions and the RETURNDATA* instructions.

## Arbitrary Precision Words

Unlike EVM, which uses 32-byte unsigned words, IELE has arbitrary-precision signed words.

* Because words are now explicitly signed, the SDIV, SMOD, SLT, and SGT instructions are removed, and DIV, MOD, LT, and GT are replaced with signed versions.
* An EXPMOD instruction is added to perform exponentiation modulo a particular base, and the MODEXP precompiled contract is removed.
* SIGNEXTEND is changed to convert an N-byte twos-complement representation of a signed number into its signed value.
* a TWOS instruction is added to convert a signed integer into an N-byte twos-complement representation of the number.
* Because integers are arbitrary-precision, the integer operand of BYTE now counts from the least-significant by#te instead of the most-significant.

# Partially-Designed Changes

## Functions

We intend for functions to be explicitly separated out into separate blocks with an explicit FUNCTION instruction that replaces the JUMPDEST instruction for functions, and have CALL instructions call into functions instead of program counter zero. We also intend for functions to be callable from LOCALCALL, whereas only JUMPDEST can be accessed from JUMP and JUMPI.

## Memory

Initial plans for memory are to replace it with an arbitrary-width array of arbitrary-length byte buffers, and to create instructions to save memory at either an explicit byte width or as an arbitrary-precision number.

## Gas calculations

We still need to construct a gas model for IELE.

## Contract creation

We intend to disable dynamic code generation for the CREATE instruction and replace it with an instruction that takes a set of functions within a contract and copies them into the new contract under creation. We also intend to make CREATE explicitly return failure data in registers if a REVERT instruction is reached.