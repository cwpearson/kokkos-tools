# Simple Kernel Timer

## Purpose

Simple Kernel Timer is a lightweight profiling tool that accumulates execution-time statistics for Kokkos kernels and profiling regions. It records total time and call counts per unique label, then prints or writes a summary when the application exits.

The current implementation instruments `parallel_for`, `parallel_reduce`, `parallel_scan`, `single`, and `Kokkos::Profiling::pushRegion` / `popRegion`. Kernel entries are grouped by label, while region entries are reported separately from kernels in the final output.

## Build

- Build the specific tool target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_kernel_timer kp_reader kp_json_writer
```

- This produces:

- the profiling library `kp_kernel_timer`
- `kp_reader`: reads and combines binary `.dat` outputs
- `kp_json_writer`: converts binary `.dat` outputs to JSON

## Use

- Load the tool with `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/kp_kernel_timer.so
./your-kokkos-application
```

- The tool currently records:

- `parallel_for`
- `parallel_reduce`
- `parallel_scan`
- `single`
- `Kokkos::Profiling::pushRegion` / `popRegion`

- Produced outputs:

- Default behavior is an ASCII summary printed to stdout at finalization.
- Set `KOKKOS_TOOLS_TIMER_JSON=1` to write one `HOSTNAME-PID.json` file per process in the current working directory.
- Set `KOKKOS_TOOLS_TIMER_BINARY=1` to write one `HOSTNAME-PID.dat` file per process in the current working directory.
- If neither `KOKKOS_TOOLS_TIMER_JSON` nor `KOKKOS_TOOLS_TIMER_BINARY` is enabled, the tool uses the stdout ASCII report.

- Complete binary post-processing examples:

```bash
./kp_reader rank0.dat rank1.dat
```

```bash
./kp_json_writer rank0.dat rank1.dat
```

`kp_reader` combines one or more binary `.dat` files and prints the same style of ASCII report. `kp_json_writer` combines one or more binary `.dat` files and writes JSON to stdout. These helpers are only needed for binary output files.

- Tool behavior can be adjusted with:

- `KOKKOSP_OUTPUT_DELIM`: sets the ASCII report delimiter; only the first character is used
- `KOKKOS_TOOLS_TIMER_JSON`: enables JSON file output when set to `1`, `true`, or `True`
- `KOKKOS_TOOLS_TIMER_BINARY`: enables binary file output when set to `1`, `true`, or `True`

- Example configuration for JSON output:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/kp_kernel_timer.so
export KOKKOS_TOOLS_TIMER_JSON=1
./your-kokkos-application
```

- Example configuration for binary output:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/kp_kernel_timer.so
export KOKKOS_TOOLS_TIMER_BINARY=1
./your-kokkos-application
```

- Example configuration for a custom ASCII delimiter:

```bash
export KOKKOS_TOOLS_LIBS=/path/to/kp_kernel_timer.so
export KOKKOSP_OUTPUT_DELIM=,
./your-kokkos-application
```

- Example default ASCII output:

```text
KokkosP: Simple Kernel Timer Library Initialized (sequence is 0, version: ...)

 (Type)   Total Time, Call Count, Avg. Time per Call, %Total Time in Kernels, %Total Program Time
-----------------------------------------------------------------------------

Regions:

- test region
 (Region)  0.001234 5 0.000247 0.000000 0.512000

-----------------------------------------------------------------------------
Kernels:

- named kernel
 (ParFor)  0.120000 5 0.024000 100.000000 49.830000

-----------------------------------------------------------------------------
Summary:

Total Execution Time (incl. Kokkos + non-Kokkos):               0.24081 seconds
Total Time in Kokkos kernels:                                   0.12000 seconds
   -> Time outside Kokkos kernels:                              0.12081 seconds
   -> Percentage in Kokkos kernels:                               49.83 %
Total Calls to Kokkos Kernels:                                         5
-----------------------------------------------------------------------------
```

## Notes and Limitations

- The tool aggregates by string label. Distinct kernels with the same label are merged into one entry.
- Unnamed kernels are treated as an error by the current implementation; the begin callback exits if it receives a null or empty name.
- Output files, when enabled, are written to the current working directory.
- The tool records timing at the profiling callback level and is intended as a low-overhead summary tool rather than a detailed trace.
- Regions are printed in the report, but they are not included in `Total Calls to Kokkos Kernels`.
- The default output mode is stdout ASCII.

## Source Location

The tool is defined under `profiling/simple-kernel-timer/` in the `kokkos-tools` tree. The primary implementation file is `profiling/simple-kernel-timer/kp_kernel_timer.cpp`.
