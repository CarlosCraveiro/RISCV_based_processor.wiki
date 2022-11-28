# Control Unit

## Introdution

As described before, the processor architecture is inspired on **RV32IC** standard, however, the project is working with 16 registers, 16-bit registers and 16-bit instructions, so the architecture indeed will work simillary to a **RV16IC** (*that doesn't exist at all*) with less instructions.

## Instructions
In this section the instructions supported by the Control Unit.

\begin{tabular}{|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|}
    \hline
    \multicolumn{16}{|c|}{Instruction bits} & Meaning \\
    \hline
    0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & \\
    \hline
    \multicolumn{2}{|c|}{Multi-Column} & Column 3 & & & & & & & & & & &  & & &\\
    \hline
    \multicolumn{2}{|c|}{00} & & & & & & & & & & &  & \multicolumn{3}{|c|}{010} & \\
    \hline
    Column 1 & a& a& a& & a& a & a & a & a & a & a & a & a & Column 2 & Column 3 & \\
    \hline
\end{tabular}


## Registers