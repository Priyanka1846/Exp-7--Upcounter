# Exp-7--Upcounter

STEP 5 – Open DVE
dve -full64
Other option:
dve -full64 &
A DVE environment will open.

## DVE Waveform Verification

In DVE:

●	Open the testbench hierarchy.

●	Locate the signals: clk, rst, en, count[3:0].

●	Add the signals to the waveform window.

●	Run / inspect the waveform.

●	Verify that count increments by 1 on every rising edge of clk while en = 1 and rst = 0.

●	Verify that count holds its present value whenever en = 0.

●	Confirm that count wraps from 1111 back to 0000 after the 16th enabled clock edge (overflow).

●	Confirm that count resets to 0000 immediately whenever rst = 1, independent of clk.

The waveform should agree with the state transition table.

## Expected Result

The 4-bit Synchronous Up-Counter was realized using Verilog HDL, with the characteristic behaviour:

count(next) = count + 1   (when en = 1), wrapping from 1111 to 0000

The design was compiled and simulated using Synopsys VCS, and the functionality was verified using DVE waveform analysis, matching the expected state transition table.

## Output

<img width="1279" height="679" alt="exp7" src="https://github.com/user-attachments/assets/2c035bc6-5d3f-4bee-a914-37cf7ba225bc" />


## Viva-Voce Questions

●	What is the difference between a synchronous counter and a ripple (asynchronous) counter?

●	What is the modulus of this counter, and how is it related to the number of bits?

●	What happens to the count value on overflow, and why is this called 'wrap-around'?

●	What is the purpose of the enable (en) input, and what would happen if it were removed?

●	How would you modify this design to create a down-counter?

●	How would you modify this design to create an up/down counter with a direction control input?

●	What is the difference between a synchronous and an asynchronous reset, and which one is used here?

●	Why is a VCD file generated, and what does $dumpvars(0, tb) do?

●	How would you extend this design to an 8-bit or a mod-10 (decade) counter?

## Result

Thus, the 4-bit Synchronous Up-Counter was designed, implemented using Verilog HDL, successfully simulated using Synopsys VCS, and verified using Synopsys DVE.

