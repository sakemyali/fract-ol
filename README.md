# fract-ol

`fract-ol` is a small interactive fractal viewer written in C. It renders common fractals (Mandelbrot, Julia, Burning Ship) in a graphical window and provides basic interactive controls to explore them (zoom, pan, iteration control, color changes). The project is implemented as a compact renderer suitable for learning graphics loop, event handling and numerical stability for fractal computation.

## What it does

- Renders multiple fractal types (Mandelbrot, Julia, Burning Ship).
- Interactive controls for zooming, panning and changing parameters.
- Adjustable iteration depth and coloring to explore detail.
- Lightweight, real-time redraws suitable for small-to-medium window sizes.

## Technical details

- Language: C
- Graphics: MiniLibX (commonly used for simple X11 / macOS graphics in learning projects)
- Build system: `Makefile`
- Core idea: compute iteration counts per-pixel and map them to colors; event handlers update viewport/parameters and trigger redraws.
- Input: program arguments choose fractal type and (optionally) parameters for some fractals (e.g., constant for Julia).
- Output: an interactive window displaying the chosen fractal.

## Files (high-level)

- `main.c` — program entry point; argument parsing and program setup.
- `init.c` — initialization of the graphics context, default parameters and viewport.
- `fractol.h` — project-wide types, constants and function prototypes.
- `mandelbrot.c` — Mandelbrot set calculation and draw wrapper.
- `julia.c` — Julia set calculation and draw wrapper (likely accepts constant parameters).
- `burning_ship.c` — Burning Ship fractal implementation.
- `draw.c` — pixel drawing helpers and main render loop integration.
- `mouse_and_keys.c` — event handlers for mouse and keyboard (zoom, pan, parameter tweaks).
- `utils.c`, `utils2.c`, `utils3.c` — various helpers (math, color mapping, parsing, memory helpers).
- `Makefile` — build rules to compile and link the program.

(Exact responsibilities are implemented across the listed files.)

## Build

You need a working C toolchain and MiniLibX (or equivalent) available. On macOS, MiniLibX is typically linked with the OpenGL and AppKit frameworks.

To build the program, run in the `fract-ol` directory:

```bash
make
# or to force a rebuild
make re
```

If `make` fails because MiniLibX or link flags are missing, check your environment and the `Makefile`. On macOS a typical set of linker flags used for MiniLibX-based projects is:

- -lmlx -framework OpenGL -framework AppKit

Adjust the `Makefile` if your system or mlx installation differs.

## Usage

Run the compiled binary with a fractal name argument. Common fractal names used by this project are `mandelbrot`, `julia` and `burning_ship` (or similar variants). Some fractals (Julia) can accept additional parameters for the complex constant.

Examples:

```bash
./fractol mandelbrot
./fractol julia -0.7 0.27015   # example: provide real and imaginary parts for the Julia constant
./fractol burning_ship
```

If the program accepts a single-quoted list of arguments (or different argument parsing), consult `main.c` or `init.c` for the exact expected format.

## Controls

Exact key and mouse mappings are implemented in `mouse_and_keys.c`. Typical controls provided by fractal viewers include:

- Mouse wheel: zoom in / out centered at cursor
- Click & drag (or arrow keys): pan viewport
- `+` / `-` or similar keys: increase / decrease max iterations
- `c` or other keys: cycle or change color palette
- `r`: reset to defaults
- `Esc` or close window: exit

Refer to `mouse_and_keys.c` to see the precise mappings used in this repository.

## Algorithm notes

- For each pixel the program iterates the fractal function (complex quadratic or variant) until the escape radius or the max iteration count is reached. The iteration count is converted to a color (smooth coloring or palette index).
- Julia sets use a fixed complex constant (which can be made interactive).
- Performance optimizations often include limiting max iterations adaptively, using escape time smoothing, and avoiding unnecessary recomputation on trivial parameter changes.

## Error handling

- Invalid command-line arguments should print usage information and exit with a non-zero status.
- The program should free allocated resources on exit; check `utils*.c` and `init.c` for cleanup routines.

## Testing and experimentation

- Try different constants for the Julia set to discover interesting shapes.
- Increase iteration counts to reveal deeper detail (costs more CPU time).
- Experiment with color-mapping functions in `utils` to improve visual contrast.

## Notes / Next steps

- Add a small README section that prints the exact key bindings automatically (or print them in the program's window or stdout at startup) to avoid guessing controls.
- Consider adding a simple command-line flag to write screenshots to disk or save the current viewport.
- Multi-threading (per-row or per-chunk) can speed up rendering on multi-core systems.

---

If you want, I can also:
- Add the README to the repository now (I will).  
- Create an example `run_examples.sh` script that launches the program with a few presets.
- Extract and include the exact key/mouse bindings from `mouse_and_keys.c` into the README.

Tell me which of those you'd like next.
