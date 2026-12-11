# fract-ol

An interactive viewer for the Mandelbrot set, Julia sets and the Burning Ship fractal, written in C on MiniLibX and X11.

![A mini Mandelbrot set surrounded by rainbow spirals, 858 iterations](assets/hero.png)

The picture is the Mandelbrot set about 4,500 times deeper than the launch view, near 0.2925 + 0.0149i, with the iteration limit at 858.

## Example

```
$ ./fractol
Usage:
  ./fractol mandelbrot
  ./fractol burningship
  ./fractol julia <cx> <cy>
$ ./fractol julia 0.3 abc
Error: cx and cy must be valid numbers.
```

Julia takes the constant c on the command line; without the two numbers it uses c = -0.745429 + 0.05i. The window is 700 x 700.

![Mandelbrot set, Julia set for c = -0.70176 - 0.3842i, Burning Ship close-up](assets/gallery.png)

Left to right: the Mandelbrot set, `./fractol julia -0.70176 -0.3842` as it opens, and a Burning Ship close-up near -1.76 - 0.035i at 330 iterations.

## Controls

| Input | Effect |
|---|---|
| Mouse wheel | zoom in or out by 1.42x around the cursor, and raise or lower the iteration limit by 10 (42 to 4200) |
| Arrow keys | move the view by 42 pixels |
| `p` / `m` | raise / lower the iteration limit by 42 (42 to 4200) |
| `c` | shift the palette |
| `j` | random real part of c in [-1.5, 1.5], Julia only; the imaginary part stays |
| `r` | reset zoom, position, colour and iteration limit |
| `Esc`, window close | quit |

![Zooming from the whole Mandelbrot set into the mini Mandelbrot, one wheel notch per frame](assets/zoom.gif)

## How it works

- Pixel (x, y) maps to the point (x / zoom + offset_x, y / zoom + offset_y). At launch zoom is 300 pixels per unit and both offsets are -1.21, so the window covers -1.21 to 1.12 on each axis. The y axis is not flipped: positive imaginary values are drawn below the real axis.
- Zooming in keeps the point under the cursor in place: the new offset is `(x / zoom + offset) - x / (zoom * 1.42)`, then zoom is multiplied by 1.42. Each notch in adds 10 iterations and each notch out takes 10 off, so detail keeps up with depth. Arrow keys move the offset by `42 / zoom`, which is 42 screen pixels at any depth.
- The loop has no radius-2 test: it stops when `zx*zx + zy*zy` reaches `DBL_MAX`. Over the Mandelbrot launch view that costs about 9 extra iterations per escaping point compared with stopping at |z| > 2.
- Burning Ship is the Mandelbrot loop with `zy = fabs(2*zx*zy) + cy`, which is the usual (|x| + i|y|)^2 + c. The code also stores `zx = fabs(zx*zx - zy*zy + cx)`; that changes nothing, because zx is then only squared or used inside the other `fabs`. Julia starts z at the pixel and keeps c fixed.
- An escaping pixel gets `color * i` (Julia: `color * (i % 255)`) with `color` 0xFCBE11 by default; points that reach the limit are black.
- Every key except Escape, and every mouse button event, recomputes all 490,000 pixels on one thread into a MiniLibX image, then puts the image in the window.

## Build and run

Linux with the X11, Xext and zlib development packages. The Makefile expects MiniLibX in `minilibx-linux/`, which is not in the repo:

```sh
git clone https://github.com/42Paris/minilibx-linux.git
make
./fractol julia -0.8 0.156
```

The pictures are offscreen renders made with the project's own drawing code.
