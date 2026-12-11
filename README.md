# 4-BIT-RIPPLE-COUNTER

**AIM:**

To implement  4 Bit Ripple Counter using verilog and validating their functionality using their functional tables

**SOFTWARE REQUIRED:**

Quartus prime

**THEORY**

**4 Bit Ripple Counter**

A binary ripple counter consists of a series connection of complementing flip-flops (T or JK type), with the output of each flip-flop connected to the Clock Pulse input of the next higher-order flip-flop. The flip-flop holding the least significant bit receives the incoming count pulses. The diagram of a 4-bit binary ripple counter is shown in Fig. below.

![image](https://github.com/naavaneetha/4-BIT-RIPPLE-COUNTER/assets/154305477/cb4b74d4-31ab-4359-95d0-d22e67daba13)

In timing diagram Q0 is changing as soon as the negative edge of clock pulse is encountered, Q1 is changing when negative edge of Q0 is encountered(because Q0 is like clock pulse for second flip flop) and so on.

![image](https://github.com/naavaneetha/4-BIT-RIPPLE-COUNTER/assets/154305477/a573a7d6-014e-4e54-93e6-e2ac9530960b)

![image](https://github.com/naavaneetha/4-BIT-RIPPLE-COUNTER/assets/154305477/85e1958a-2fc1-49bb-9a9f-d58ccbf3663c)

**Procedure**

1. Open Quartus Prime and create a new project for the 4-Bit Ripple Counter.
2. Create a new Verilog HDL file and enter the Verilog program.
3. Save the file with a suitable name.
4. Compile the program and check for errors.
5. Create a testbench and apply clock pulses to test the counter.
6. Run the simulation and observe the output waveforms.
7. Verify the output sequence from 0000 to 1111.


**PROGRAM**

Program for 4 Bit Ripple Counter and verify its truth table in quartus using Verilog programming.

 Developed by:Lakshmi pavithra M
 
 RegisterNumber:212225220055
 ```
 module exp12(q, clk, reset);

output [3:0] q;
input clk, reset;

T_FF tff0(q[0], clk, reset);
T_FF tff1(q[1], q[0], reset);
T_FF tff2(q[2], q[1], reset);
T_FF tff3(q[3], q[2], reset);

endmodule


module T_FF(q, clk, reset);

output q;
input clk, reset;

wire d;

D_FF dff0(q, d, clk, reset);

not n1(d, q);

endmodule


module D_FF(q, d, clk, reset);

output q;
input d, clk, reset;

reg q;

always @(negedge clk or posedge reset)
begin
   if (reset)
       q = 1'b0;
   else
       q = d;
end

endmodule
```

**RTL LOGIC FOR 4 Bit Ripple Counter**

<img width="1767" height="407" alt="image" src="https://github.com/user-attachments/assets/f031f503-3f00-4f47-b7d5-b44a809feffe" />


**TIMING DIGRAMS FOR 4 Bit Ripple Counter**

<img width="1437" height="721" alt="image" src="https://github.com/user-attachments/assets/c2c60b90-8f85-48c2-ac16-5f3b72da8bc8" />


**RESULT**

The 4-bit Ripple Counter was successfully designed and its counting operation was verified.
