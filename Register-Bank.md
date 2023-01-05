# Register Bank

The following sections present the main concepts about registers and a description of the implementation of the project's register bank.
## Introduction

Registers are sequential circuits composed of Flip-Flops, and within the context of computer organization, they occupy the memory hierarchy's highest level.

One of its main characteristics is volatility, so the stored data are lost when its energy supply is interrupted. Therefore, its core function is simple: store a word of "N" bits for a certain period.

The registers commonly have the following terminals:
| Size (bits) | Input/Output | Terminal name |
| :---------: | :----------: | :------------ |
| N           | Input        | Data input    |
| N           | Output       | Data output   |
| 1           | Input        | Clock         |
| 1           | Input        | Set/Reset     |
| 1           | Input        | Clock Enable  |

In an architecture, registers exists into two distinct classes: data registers, used by ISA and visible to the programmer, and auxiliary registers, primal for the correct functioning of the architecture but invisible to the programmer.

<!-- Describes the grouping forming a bank -->
## RV16Cm

<!-- Explains the registers in RV16Cm Architecture -->
