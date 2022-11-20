The ALU(arithmetic logical unit) is the switching circuit whose function is to perform arithmetical operations on hardware. This operations can be sum, subtraction or multiplication, for example.
In this project, the ALU model used  has 5 functionalities: sum, subtraction, logical AND, logical OR and SLT. 

## Overall description

Sum is implemented via digital logic of full adders, and subtraction is basically summing a number to the other's two's complement(it's negative value). Logical AND and OR basically need AND and OR gates for the N bits two numbers. SLT(set if less than) sets true if the second number is less than the first, so it functions basically by subtracting two numbers and verifying if the result is less than 0 or greater than/equal to 0. To choose between this 5 functions, 3 control bits will be needed - named `ALUControl[2:0]`

The following tables describe the opcodes of the 5 functions of ALU based on `ALUControl[2:0]` and the result of SLT function.
| **Opcode** | **Operation**  |
|:---:|:---:|
| 000 | A + B|
| 001 | A - B |
| 010 | A and B |
| 011 | A or B |
| 100 | - |
| 101 | SLT |
| 110 | - |
| 111 | - |
1. Table that describes the operations of ALU according to opcode(`ALUControl[2:0]`)

| **A >= B** | **A < B** |
|:---:|:---:|
| 00000000 | 00000001 |
2. Table that describes the result of SLT function given the inputs A and B

## Specific implementation





