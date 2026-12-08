# Binary Neural Network on FPGA

An MNIST digit classifier with binarized weights, designed as hardware blocks in **VHDL** for an Intel **Cyclone IV E** FPGA, with the model trained in Python. Team project, 2023.

## What's in it

**Model (Python / TensorFlow).** `model.py` and `bnn.ipynb` train a binarized network on MNIST. Weights, test images and normalization parameters are exported as memory initialization files (`mif/`) so the hardware reads them from on-chip ROM.

**Hardware blocks (VHDL).** Each layer of the inference path is its own component in `src/components/`:

| Block | Job |
| --- | --- |
| `binMatxbinVec`, `binMatxfullPrecisionVec` | Binary matrix × vector multiply (XNOR + popcount) |
| `popcnt`, `full_adder` | Popcount tree |
| `mean`, `prevariance`, `x_norm`, `BatchNormalization` | Batch normalization |
| `reLU`, `soft_max` | Activations and output layer |
| `ROMreader`, `address_counter`, `addresscalculator` | Weight and input fetch from ROM |

`vhdl/` has sized variants (256×128 and 128×10 layers, 128/256-bit popcount).

**Verification.** Every block has a self-contained ModelSim testbench in `src/testbenches/` and `vhdl/*_tb.vhd`, checked against values from the Python model.

## Status

The layer blocks are built and unit-verified. The top level (`src/bnn.vhd`) that chains them end to end is not finished.

## Tools

VHDL · Quartus · ModelSim · Python · TensorFlow
