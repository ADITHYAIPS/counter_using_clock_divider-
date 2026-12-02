# 4-Bit Up/Down Counter and MOD-10 Counter Using Clock Divider

## EXP NO: 3.B – 4-BIT UP/DOWN COUNTER AND MOD-10 COUNTER USING CLOCK DIVIDER IN FPGA

### AIM

To design and simulate a 4-bit Up/Down Counter and MOD-10 Counter using Verilog HDL, and verify their functionality using a Clock Divider in FPGA (Vivado 2023.1).

### APPARATUS REQUIRED

- Vivado 2023.1

---

### PROCEDURE

**1. Launch Vivado 2023.1**
- Open Vivado and create a new RTL project.

**2. Design the Verilog Code**

Write the Verilog code for the following modules:
- 4-bit Up/Down Counter
- MOD-10 Counter
- Clock Divider

**3. Create the Testbench**
- Write a testbench to simulate counter behavior.
- Apply clock and reset signals and monitor the outputs.

**4. Create the Verilog Files**
- Add the design modules and testbench to the Vivado project.

**5. Run Simulation**
- Run Behavioral Simulation.

**6. Observe the Waveforms**

Verify the following counting sequences:

| Counter | Counting Sequence |
|---|---|
| Up Counter | 0 → 15 |
| Down Counter | 15 → 0 |
| MOD-10 Counter | 0 → 9 → 0 |

**7. Save and Document Results**
- Capture waveform screenshots and save simulation logs.

### IMPORTANT NOTE – VIVADO FILE ORGANIZATION

The following files must be added under **Design Sources**:

```text
clock_divider.v
up_down_counter.v
mod10_counter.v
top_counter.v
```

- `top_counter.v` is the Top Module.
- After adding the files, right-click `top_counter` and select **Set as Top**.
- `tb_counter.v` is the Testbench and is used only for simulation.

---

## 1. CLOCK DIVIDER

### Verilog Code

```verilog
module clock_divider(
    input clk,
    input rst,
    output reg slow_clk
);

    reg [24:0] count;

    always @(posedge clk or posedge rst) begin
        if (rst) begin
            count <= 0;
            slow_clk <= 0;
        end
        else begin
            count <= count + 1;
            slow_clk <= count[24];   // Divide clock
        end
    end

endmodule
```

### Testbench – Clock Divider

```verilog
`timescale 1ns / 1ps

module tb_clock_divider();

    // Inputs
    reg clk;
    reg rst;

    // Outputs
    wire slow_clk;

    // Instantiate the Unit Under Test (UUT)
    clock_divider uut (
        .clk(clk),
        .rst(rst),
        .slow_clk(slow_clk)
    );

    // Generate a 100 MHz clock (10ns period)
    always #5 clk = ~clk;

    initial begin
        // Initialize Inputs
        clk = 0;
        rst = 1;

        // Apply reset for 20ns
        #20;
        rst = 0;

        // Run simulation for a set duration
        // (Tip: Reduce register width to [2:0] in the module
        // if you want to see toggles quickly)
        #1000;

        $finish;
    end

    // Monitor signals in the console
    initial begin
        $monitor("Time = %0t ns | Reset = %b | Count = %d | Slow Clock = %b",
                 $time, rst, uut.count, slow_clk);
    end

endmodule
```

### Simulation Output – Clock Divider

<img width="1920" height="1080" alt="Clock Divider Simulation Output" src="https://github.com/user-attachments/assets/059b0822-cc98-4b2b-bd37-e6d07f691410" />

---

## 2. 4-BIT UP/DOWN COUNTER

### Verilog Code

```verilog
module up_down_counter(
    input clk,
    input rst,
    input mode,          // 1 = Up, 0 = Down
    output reg [3:0] count
);

    always @(posedge clk or posedge rst) begin
        if (rst)
            count <= 4'b0000;
        else if (mode)
            count <= count + 1;
        else
            count <= count - 1;
    end

endmodule
```

### Testbench – Up/Down Counter

```verilog
`timescale 1ns / 1ps

module tb_up_down_counter();

    // Inputs
    reg clk;
    reg rst;
    reg mode;

    // Outputs
    wire [3:0] count;

    // Instantiate the Unit Under Test (UUT)
    up_down_counter uut (
        .clk(clk),
        .rst(rst),
        .mode(mode),
        .count(count)
    );

    // Generate a 100 MHz clock (10ns period)
    always #5 clk = ~clk;

    initial begin
        // Initialize Inputs
        clk = 0;
        rst = 1;
        mode = 1; // Default to Up mode

        // Hold reset for 20ns
        #20;
        rst = 0;

        // Test Up Counting (mode = 1)
        // for enough cycles to see a wrap-around
        #180;

        // Switch to Down Counting (mode = 0)
        mode = 0;
        #180;

        // Test reset during operation
        rst = 1;
        #20;
        rst = 0;

        // Count up again briefly
        mode = 1;
        #60;

        $finish;
    end

    // Monitor signals in the console
    initial begin
        $monitor("Time = %0t ns | Reset = %b | Mode = %s | Count = %b (%d)",
                 $time, rst, (mode ? "UP" : "DOWN"), count, count);
    end

endmodule
```

### Simulation Output – 4-Bit Up/Down Counter

<img width="1920" height="1080" alt="Up/Down Counter Simulation Output" src="https://github.com/user-attachments/assets/dde43f13-7f6b-4ca1-9885-c294f0b44d67" />

---

## 3. MOD-10 COUNTER

### Verilog Code

```verilog
module mod10_counter(
    input clk,
    input rst,
    output reg [3:0] count
);

    always @(posedge clk or posedge rst) begin
        if (rst)
            count <= 4'b0000;
        else if (count == 4'd9)
            count <= 4'b0000;
        else
            count <= count + 1;
    end

endmodule
```

### Testbench – MOD-10 Counter

```verilog
`timescale 1ns / 1ps

module tb_mod10_counter();

    // Inputs
    reg clk;
    reg rst;

    // Outputs
    wire [3:0] count;

    // Instantiate the Unit Under Test (UUT)
    mod10_counter uut (
        .clk(clk),
        .rst(rst),
        .count(count)
    );

    // Generate a 100 MHz clock (10ns period)
    always #5 clk = ~clk;

    initial begin
        // Initialize Inputs
        clk = 0;
        rst = 1;

        // Hold reset for 20ns
        #20;
        rst = 0;

        // Run simulation long enough to see
        // multiple wrap-arounds
        #150;

        // Test reset mid-run
        rst = 1;
        #15;
        rst = 0;

        // Let it count a bit more
        #50;

        $finish;
    end

    // Monitor signals in the console
    initial begin
        $monitor("Time = %0t ns | Reset = %b | Count = %b (%0d)",
                 $time, rst, count, count);
    end

endmodule
```

### Simulation Output – MOD-10 Counter

<img width="1920" height="1080" alt="MOD-10 Counter Simulation Output" src="https://github.com/user-attachments/assets/9260d093-bc97-4363-bf04-86bd845fc6d4" />

---

## 4. TOP MODULE (USING CLOCK DIVIDER)

### Verilog Code

```verilog
module top_counter(
    input clk,
    input rst,
    input mode,
    output [3:0] updown_out,
    output [3:0] mod10_out
);

    wire slow_clk;

    // Instantiate Clock Divider
    clock_divider cd(
        .clk(clk),
        .rst(rst),
        .slow_clk(slow_clk)
    );

    // Instantiate Up/Down Counter (driven by slow_clk)
    up_down_counter ud(
        .clk(slow_clk),
        .rst(rst),
        .mode(mode),
        .count(updown_out)
    );

    // Instantiate MOD-10 Counter (driven by slow_clk)
    mod10_counter m10(
        .clk(slow_clk),
        .rst(rst),
        .count(mod10_out)
    );

endmodule
```

### Testbench – Top Module

```verilog
`timescale 1ns / 1ps

module tb_top_counter();

    // Inputs
    reg clk;
    reg rst;
    reg mode;

    // Outputs
    wire [3:0] updown_out;
    wire [3:0] mod10_out;

    // Instantiate the Top Module (UUT)
    top_counter uut (
        .clk(clk),
        .rst(rst),
        .mode(mode),
        .updown_out(updown_out),
        .mod10_out(mod10_out)
    );

    // Generate a 100 MHz master clock (10ns period)
    always #5 clk = ~clk;

    initial begin
        // Initialize Inputs
        clk = 0;
        rst = 1;
        mode = 1; // Start with Up mode for the up/down counter

        // Hold reset for 20ns
        #20;
        rst = 0;

        // Let the counters run in Up mode
        #400;

        // Switch up/down counter to Down mode
        mode = 0;
        #400;

        // Test reset behavior mid-operation
        rst = 1;
        #20;
        rst = 0;

        // Run a bit longer
        #200;

        $finish;
    end

    // Monitor signals in the console
    initial begin
        $monitor("Time = %0t ns | Rst = %b | Mode = %b | SlowClk = %b | UpDown = %0d | Mod10 = %0d",
                 $time, rst, mode, uut.slow_clk, updown_out, mod10_out);
    end

endmodule
```

### Simulation Output – Top Module Using Clock Divider

<img width="1920" height="1080" alt="Top Module Simulation Output" src="https://github.com/user-attachments/assets/dbd328d2-54fa-4afc-b1bd-534eddff3a44" />

---

## CONCLUSION

The 4-bit Up/Down Counter and MOD-10 Counter were successfully designed using Verilog HDL and verified through simulation in Vivado 2023.1.

The clock divider was used to generate a slower clock suitable for FPGA implementation. The waveform analysis confirmed correct counting sequences in both Up/Down and MOD-10 modes.
