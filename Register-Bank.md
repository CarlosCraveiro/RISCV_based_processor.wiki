# Register Bank

The following sections present the main concepts about registers and a description of the implementation of the project's register bank.

## Introduction

Registers are sequential circuits composed of Flip-Flops, and within the context of computer organization, they occupy the memory hierarchy's highest level.

One of its main characteristics is volatility, so the stored data are lost when its energy supply is interrupted. Therefore, its core function is simple: store a word of "N" bits for a certain period.

## General overview

The registers commonly have the following terminals:
| Size (bits) | Input/Output | Terminal name |
| :---------: | :----------: | :------------ |
| N           | Input        | Data input    |
| N           | Output       | Data output   |
| 1           | Input        | Clock         |
| 1           | Input        | Set/Reset     |
| 1           | Input        | Clock Enable  |

In an architecture, registers exist into two distinct classes: data registers, used by ISA (Instruction Set Architecture) and visible to the programmer, and auxiliary registers, primal for the correct functioning of the architecture but invisible to the programmer.

The register bank consists of a collection of data registers grouped together forming a bank that can be accessed through a defined terminal interface.

The next section describes this interface and provides implementation details.

## RV16Cm's register bank specification

The adopted approach consists on a bank composed by 16 registers with 16 bit word size each. They are accessed... 

<!-- Explains the registers in RV16Cm Architecture -->
