The so called Golden Top module is the project's main module, which instantiates all the other described modules and wraps them up on a single project. This section will firstly describe the conceived processor and later discuss the code implementation.

# Processor Organization

The processor's organization can be sumarized on the following schematic:

![esquematico_RISCVprocessor](https://user-images.githubusercontent.com/86900023/210291512-8fb200d6-1bef-40a7-88a7-0ff7968d43fe.PNG)
1. Schematic of the entire processor. Source: Adapted from e Digital Design and Computer Architecture - RISC-V Edition (Sarah Harris and David Harris)

The above schematic is a modified version of the schematic found on the referenced book and consists on an adapted version of a multi-cycle RISC-V architecture. The identified modules will be discusses on following subsections.

##