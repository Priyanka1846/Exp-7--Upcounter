# Exp-7--Upcounter
# Design and Verification of a 4-bit Synchronous Up-Counter
## Aim
To design and verify a 4-bit Synchronous Up-Counter using Verilog HDL, and to observe its behaviour using a testbench and VCD waveform.

## Theory / Synopsis
A synchronous up-counter is a sequential circuit whose output increments by one on every active edge of a common clock, all flip-flops being clocked together (hence 'synchronous', as opposed to a ripple counter where each stage clocks the next). Here a 4-bit counter is realized, so the count cycles through 0000 to 1111 (0 to 15 in decimal) and then wraps around (overflows) back to 0000.

An enable input (en) is included so that the counter only increments when en = 1 and simply holds its value when en = 0. An active-high asynchronous reset clears the count to zero irrespective of the clock.

## Functional Description

On every rising edge of clk:

if (rst) count <= 4'b0000;

else if (en) count <= count + 1;   // increments, wraps 1111 -> 0000

else count <= count;                // holds present value

## Design / RTL Program
// gedit up_counter.v
 
module up_counter (
    input  wire       clk,    // clock
    input  wire       rst,    // asynchronous active-high reset
    input  wire       en,     // count enable
    output reg  [3:0] count   // 4-bit count output
);
    always @(posedge clk or posedge rst) begin
        if (rst)
            count <= 4'b0000;
        else if (en)
            count <= count + 1'b1;   // increment, wraps 1111 -> 0000
        else
            count <= count;          // hold
    end
endmodule



## Testbench Program

// gedit tb7.v
 
module tb7;
    reg  clk, rst, en;
    wire [3:0] count;
 
    // Instantiate the up-counter
    up_counter uut (
        .clk(clk),
        .rst(rst),
        .en(en),
        .count(count)
    );
 
    // ---- Clock generation: 10 time-unit period ----
    initial clk = 0;
