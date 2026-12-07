# ShrikeGFX-HDL (`shrike-gfx`)

**ShrikeGFX-HDL** is an open-source, zero-framebuffer Verilog HDL display controller library built for the **Renesas SLG47910 ForgeFPGA** on the **Vicharak Shrike-Lite** and **Shrike-Fi** development boards.

### Who Is This For?
This library is designed for FPGA developers, embedded hardware engineers, and students working with resource-constrained FPGAs (like the 1K-LUT ForgeFPGA) who need to drive **ST7789 TFT LCDs** or **SSD1306 / SH1106 monochrome OLEDs** over SPI without dedicating on-chip RAM to a framebuffer.

### What It Does
Instead of storing a full frame in memory, ShrikeGFX-HDL computes pixels on the fly from live `(x, y)` coordinates using a combinational shader and streams them directly over SPI. It includes ready-to-use initialization sequences, dirty-window updates, and lightweight UI widgets (progress bars, digital oscilloscope traces, and a 5x7 text ROM).

---

## Architecture

```text
                       +------------------------+
  start + dirty box -->| ST7789 window streamer |-- CASET / RASET / RGB565 --+
                       +------------------------+                           |
                                  ^ x,y                                      v
                       +------------------------+                 +------------------+
                       | Coordinate shader      |                 | SPI mode-0 master|--> TFT
                       | text + bar + scope     |                 | reset / CS / DC  |
                       +------------------------+                 +------------------+
                                                                           ^
                       +------------------------+                          |
  start + dirty box -->| OLED page engine       |-- page bytes -------------+
                       +------------------------+        separate SPI instance --> OLED
```

For dual-display setups, instantiate one display wrapper per panel with independent SPI pins and clock settings. Each wrapper manages its own reset sequencer, initialization ROM, and SPI serializer.

---

## Repository Structure

The organized library lives inside [`shrike-gfx/`](shrike-gfx/) (with a downloadable archive in `GFX.zip`):

| Path | Description |
| :--- | :--- |
| `shrike-gfx/rtl/` | Core Verilog RTL modules (SPI master, init ROMs, ST7789/OLED wrappers, widgets) |
| `shrike-gfx/examples/` | Complete 240x240 ST7789 dashboard demo (`dashboard_shader.v`, `shrike_gfx_example_top.v`) |
| `shrike-gfx/constraints/` | Reference PCF pin-assignment templates for Shrike-Lite and Shrike-Fi |
| `shrike-gfx/pinmaps/` | Board-specific Pmod wiring notes (`shrike_lite.md`, `shrike_fi.md`) |

### RTL Modules (`shrike-gfx/rtl/`)

| File | Purpose |
| :--- | :--- |
| `spi_display_master.v` | SPI mode-0 byte transport, clock divider, transaction CS, per-byte DC, and hardware reset timing |
| `shrike_gfx_init.v` | Compact initialization tables for ST7789, SSD1306, and SH1106 |
| `shrike_gfx_st7789.v` | Complete ST7789 wrapper with initialization and dirty-window pixel streaming |
| `gfx_st7789_stream.v` | Sends inclusive `CASET`/`RASET` windows and RGB565 pixels computed from live coordinates |
| `shrike_gfx_oled.v` | Complete 128x64 monochrome OLED wrapper |
| `gfx_oled_engine.v` | Page-addressed SSD1306/SH1106 writer; packs eight live pixels per output byte |
| `widget_text_rom.v` | Combinational 5x7 font subset (`0-9`, `A-F`, `P/W/M/V/I/H/Z/O/L/T/R`, space, `-`, `.`, `:`, `%`) |
| `widget_bar.v` | Coordinate hit and fill tests for horizontal bar widgets |
| `widget_scope.v` | One-bit digital trace rendered from a packed sample-history shift register |

---

## Module Hierarchy

Your FPGA top module only needs to instantiate a high-level display wrapper and your combinational pixel shader:

```text
your_top
├── shrike_gfx_st7789  (or shrike_gfx_oled)
│   ├── spi_display_master
│   ├── shrike_gfx_init
│   └── gfx_st7789_stream  (or gfx_oled_engine)
└── your pixel shader (e.g., dashboard_shader)
    ├── widget_bar
    ├── widget_scope
    └── widget_text_rom
```

---

## Quick Start (Renesas Go Configure)

1. Clone this repository or extract `GFX.zip`.
2. In **Renesas Go Configure**, create or open your ForgeFPGA Verilog project and add all files from `shrike-gfx/rtl/`.
3. To run the built-in 240x240 ST7789 demo, also add `shrike-gfx/examples/dashboard_shader.v` and `shrike-gfx/examples/shrike_gfx_example_top.v`, then set `shrike_gfx_example_top` as your top module.
4. Map `spi_sck`, `spi_mosi`, `display_cs_n`, `display_dc`, and `display_rst_n` to your board's Pmod-connected GPIOs in the I/O Planner (with output enable asserted). Drive `clk_en` high to enable the internal oscillator.
5. Connect an active-low reset to `rst_n`, adjust panel parameters (`X_OFFSET`, `Y_OFFSET`, `CS_PIN_PRESENT`) if needed, and generate the bitstream.

> **Note for CS-less 240x240 ST7789 modules:** Set `.CS_PIN_PRESENT(0)` in the wrapper instantiation. For 135x240 modules, configure `X_OFFSET` to match your panel's controller RAM offset.

---

## Example Instantiation (ST7789)

```verilog
wire [15:0] pixel_x, pixel_y, pixel_rgb565;
wire pixel_active, start_ready, display_busy, frame_done, init_done;

dashboard_shader layer (
    .pixel_x(pixel_x), .pixel_y(pixel_y),
    .duty_fill_width(duty_fill_width), .trace_history(trace_history),
    .char_code(8'h50), .text_x0(16'd8), .text_y0(16'd8),
    .pixel_rgb565(pixel_rgb565)
);

shrike_gfx_st7789 #(
    .CLK_HZ(50000000), .SPI_HZ(12500000),
    .X_OFFSET(0), .Y_OFFSET(0)
) tft (
    .clk(clk), .rst_n(rst_n), .start(frame_start), .start_ready(start_ready),
    .win_x0(16'd0), .win_y0(16'd0), .win_x1(16'd239), .win_y1(16'd239),
    .pixel_x(pixel_x), .pixel_y(pixel_y), .pixel_active(pixel_active),
    .pixel_rgb565(pixel_rgb565), .busy(display_busy), .done(frame_done),
    .init_done(init_done), .spi_sck(spi_sck), .spi_mosi(spi_mosi),
    .display_cs_n(display_cs_n), .display_dc(display_dc),
    .display_rst_n(display_rst_n)
);
```

For **SSD1306 / SH1106 OLEDs**, instantiate `shrike_gfx_oled` with `DISPLAY_TYPE=1` (SSD1306) or `DISPLAY_TYPE=2` (SH1106, typically with `COLUMN_OFFSET=2`).

---

## Pmod Signal Wiring (3.3 V Logic Only)

| Pmod Pin | Display Signal |
| :--- | :--- |
| 1 | `spi_sck` |
| 2 | `spi_mosi` |
| 3 | `display_dc` |
| 4 | `display_rst_n` |
| 5 | `GND` |
| 6 | `3.3 V` |
| 7 | `display_cs_n` (omit if `CS_PIN_PRESENT=0`) |
| 8 | Optional backlight control (TFT only) |

See `shrike-gfx/pinmaps/shrike_lite.md` and `shrike-gfx/pinmaps/shrike_fi.md` for board-specific notes. On Shrike-Lite, avoid FPGA `GPIO17`/`GPIO18` unless you have accounted for their default zero-ohm links to the RP2040.

---

## Resource Notes

- **Zero framebuffer / pixel RAM:** Pixels are generated combinationally on the fly.
- **Minimal state:** The example scope history uses 128 bits, and the text font is a small constant ROM.
- **Modular:** Unused display wrappers and widgets can be omitted during synthesis.

---

## Hardware Demo

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/f74a622d-8550-4a7e-b439-8e7ed2363c83" alt="Using library widget Text ROM to write in display driver" width="100%" />
      <br />
      <sub>Using library widget Text ROM to write to the display driver</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/0ddf84ff-2bde-490e-9c1e-6c267cfb1e82" alt="Bresenham line drawing algorithm on display" width="100%" />
      <br />
      <sub>Bresenham line algorithm</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/30980cf8-54bb-42e9-8d23-602bdb0aa486" alt="Text rendered on OLED display" width="100%" />
      <br />
      <sub>Text on OLED</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/ef47b89c-7c63-4647-8d40-b288432db5e4" alt="Single pixel illuminated on display" width="100%" />
      <br />
      <sub>Single pixel on display</sub>
    </td>
  </tr>
</table>

---

## License

MIT License. See [`shrike-gfx/LICENSE`](shrike-gfx/LICENSE) for details.
