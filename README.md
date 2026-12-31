# Network Packet Class Library (SystemVerilog)

## Project overview
This project builds a small class library for network packets in SystemVerilog. It demonstrates inheritance, polymorphism, virtual methods, object-handle assignment, shallow copying, deep copying, dynamic arrays, queues, and `$cast`.

## Class structure
- `Header`: stores source port, destination port, and protocol.
- `Packet`: base class containing `addr`, `data`, and a `Header` handle. It defines virtual `print()` and `copy()` methods.
- `ErrorPacket`: extends `Packet` and adds `error_flag`.
- `BigPacket`: extends `Packet` and adds a dynamic-array payload.

## Files
- `packet_pkg.sv` — package containing all class definitions.
- `packet_tb.sv` — testbench that creates objects, uses polymorphic printing, and demonstrates shallow versus deep copy.
- `PROJECT_REPORT.md` — short report and result explanation.

## Run
Use a SystemVerilog simulator that supports classes, packages, dynamic arrays, queues, and virtual methods.

### Questa/ModelSim example
```tcl
vlog -sv packet_pkg.sv packet_tb.sv
vsim -c packet_tb -do "run -all; quit"
```

### Icarus Verilog
Icarus Verilog has limited support for SystemVerilog OOP classes. Use Questa/ModelSim or another simulator with class support for this project.

## Expected behavior
1. Three packet objects (Packet, ErrorPacket, and BigPacket) are created.
2. All three are stored in a queue of `Packet` handles.
3. Calling `print()` through the base-class handles invokes the correct derived-class implementation.
4. A shallow copy shares the original `Header` object.
5. A deep copy has its own copied `Header` object.
6. After the original Header is changed, the shallow copy reflects the change while the deep copy remains unchanged.
7. `$cast` confirms that the third queue element is a `BigPacket`.

## Note
The testbench is provided as source code. Run it in your selected simulator and retain the actual console output for submission. Simulator output can vary slightly by tool.
