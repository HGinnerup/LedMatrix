# LedMatrix

A 15×15 RGB LED display you drive over Wi-Fi from your PC: play animated GIFs on it, mirror your screen to it, or set single pixels from C#.

It is a complete small system built from scratch: an ESP32 running the 225 LEDs, a compact byte protocol over TCP, a C# program that turns images into that protocol, and a laser-cut case.
The interesting part is getting GIFs to play at their natural frame rate over Wi-Fi to a microcontroller: the PC sends only the pixels that change from one frame to the next, at four bytes each.

![The finished matrix in its white case playing an animated GIF of a dancing figure](docs/matrix-playing-gif.gif)

*The matrix playing an animated GIF sent from the PC over Wi-Fi.*

## What it does

- **Animated GIFs.** The server reads every frame of a GIF, scales it to 15×15 while keeping its aspect ratio, and plays it on the matrix, looping as many times as you ask.
- **Screen mirroring.** It captures a 1920×1080 area of the desktop, scales it down and shows it on the matrix.
- **Single pixels.** From C# you can set any pixel or fill the whole matrix with one colour.
- **Wireless updates.** The ESP32 accepts new firmware over Wi-Fi (Arduino OTA), so the case never has to be opened.

## How it works

```
 PC (LedMatrixServer, C#)                        ESP32 (LedMatrix firmware)
 GIF / screen ──► scale to 15×15 ──► changed     TCP :4321 ──► ring buffer ──► 225 × WS2812B
                  pixels only ──► 800-byte  ───► UDP :1234       parser          (FastLED, GPIO 2)
                  packets                        serial
```

### The protocol

The display understands a stream of bytes.
A pixel is four bytes: one byte for its position and three for its colour (red, green, blue).
The position byte packs the column into its high four bits and the row into its low four bits.
Because a 15×15 matrix only uses positions 0 to 14, the values `0xF0` to `0xFF` can never be a pixel, so they are free to act as commands:

| Byte | Command |
| --- | --- |
| `0xF0` | Render: show the pixels received so far |
| `0xF1` | Bitmap: a BMP file follows (unfinished, see [Limits](#limits)) |
| `0xF2` | Clear the receive buffer |
| `0xFF` | Ignored |

A whole frame is 225 × 4 + 1 = 901 bytes.
For a GIF, the server compares each frame with the one before and sends only the pixels that changed, followed by Render, so a frame where little moves costs only a few bytes.

### Keeping the stream in step

Pixels carry no start marker: the display knows where a pixel begins only by counting bytes.
If a byte is lost or added, every byte after it is read in the wrong place, and colours and positions turn to noise.
Two things keep the count right:

- The server's `Flush` sends Clear ten times in a row; whatever state the display is in, at least one of them is read as a command and empties its buffer.
- Over TCP, bytes arrive in order and complete, and the display acknowledges each packet only once it has handled it.

![The matrix showing the same animation, switching between clean frames and frames full of wrong colours](docs/stream-out-of-step.gif)

*From testing the matrix: the same animation, switching between clean frames and garbled ones full of wrong colours, which is why the stream needs to stay in step.*

### The server (`LedMatrixServer/`)

A .NET Core 3.1 console program.
`LedMatrixServer.cs` turns drawing calls (`SetPixel`, `SetColor`, `RenderGif`, `DisplayComputerMonitor`) into the protocol, and hands the bytes to a transport behind the `ICommunicationLayer` interface.
There are three transports: TCP (`Tcp.cs`), UDP (`Udp.cs`) and USB serial (`Serial.cs`), each batching bytes into packets before sending.
GIF frames are decoded and scaled with `System.Drawing`.
Between frames the server can wait the GIF's own frame delay, or play as fast as the link allows.

### The firmware (`LedMatrix/`)

An Arduino sketch for the ESP32 (built for a WEMOS LOLIN32 board).
It joins your Wi-Fi, announces itself under the NetBIOS name `LedMatrix`, and listens on TCP port 4321 and UDP port 1234.
Incoming bytes go into a fixed-size ring buffer (`Buffer.h`), and the parser in `Matrix.h` reads pixels and commands from it and drives the LEDs with [FastLED](https://github.com/FastLED/FastLED).
Each TCP packet is acknowledged only after it has been processed, so TCP's flow control holds a fast sender back until the microcontroller has caught up.
TCP uses the [AsyncTCP](https://github.com/me-no-dev/AsyncTCP) library by me-no-dev, included in `LedMatrix/src/` under its own LGPL-3.0 licence.

### The case (`LaserCutouts/`)

![The laser-cut plan of the case: the front panel marked with the 15×15 grid, the box sides and the splitters](docs/laser-cut-case.png)

*The case's laser-cut plan, rendered from [`LaserCutouts/LedMatrix/EditedBox.svg`](LaserCutouts/LedMatrix/EditedBox.svg): the 15×15 grid gives each LED its own square of light.*

SVG and PDF plans for a laser-cut box: a front panel marked with the 15×15 grid, interlocking splitters that divide it into one cell per LED, and the box sides.
The notes in `LaserCutouts/LedMatrix/To do` size the power supply: 225 LEDs at up to 30 mA each need 5 V and about 7 A.

### The build

The LEDs are WS2812B strips cut into rows of 15, all laid in the same direction, with the splitter grid on top so each LED lights one cell.

| The splitter grid over the LEDs | The LED strips, all pointing the same way |
| --- | --- |
| ![The laser-cut splitter grid over 225 LEDs on a desk](docs/build-grid.jpg) | ![Four WS2812B strip segments with their +5V, Din and GND pads](docs/build-strips.jpg) |
| **The back: wiring between the strip ends** | **A colour gradient across all 225 LEDs** |
| ![Wires running between the ends of the LED strips, held down with tape](docs/build-wiring.jpg) | ![The lit matrix in the dark showing a gradient from magenta through white to yellow and green](docs/colour-range.jpg) |

## What you need

- An ESP32 board (the project uses a WEMOS LOLIN32).
- 225 WS2812B LEDs wired as one chain, row by row with every row starting on the same side, and the data line on GPIO 2.
- A 5 V power supply for the LEDs, about 7 A at full white.
- A Windows PC with the [.NET Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet/3.1), to run the server.
- The [Arduino IDE](https://www.arduino.cc/en/software) with the ESP32 board package and the FastLED library, to build the firmware.
- Optional: access to a laser cutter for the case.

## Setup

1. **Firmware.**
   Open `LedMatrix/LedMatrix.ino` and set `WIFI_SSID` and `WIFI_PASSWORD` to your network.
   Select the WEMOS LOLIN32 board with the partition scheme *Minimal SPIFFS (Large APPS with OTA)*, then upload over USB.
   The board prints the IP address it got on the serial port (115200 baud, even parity); your router's list of devices shows it too.
   Later uploads can go over Wi-Fi: the board shows up as a network port in the Arduino IDE.
2. **Server.**
   In `LedMatrixServer/Program.cs`, put the board's IP address in the `new Tcp(...)` line.
   `Program.cs` is the place to choose what to show; as committed, it clears the matrix and plays `banana.gif` in a loop, as fast as the link allows and at a tenth of full brightness.
   Put a GIF of your own next to the program under that name, or change the file name.
3. **Run.**

   ```
   cd LedMatrixServer
   dotnet run
   ```

   The console prints the frame rate as it plays.

To show your screen instead, call `matrix.DisplayComputerMonitor()` in a loop in `Program.cs`.
It captures the area 1920 pixels to the right of the main screen's corner, which is a second monitor on a two-screen setup; change the `CopyFromScreen` call in `LedMatrixServer.cs` for another area.

## Limits

- Settings are in the code: the Wi-Fi name and password in the firmware, and the board's address and the GIF's name in `Program.cs`.
- The server runs on Windows only, since it uses `System.Drawing` and screen capture; it targets .NET Core 3.1, which no longer gets updates.
- The matrix size is fixed in the code, and the protocol allows at most 15 columns and 16 rows.
- UDP can lose packets, which can put the stream out of step; TCP is the default and the one to use.
- The Bitmap command is unfinished: the server never sends it, and the firmware reads part of the file from the USB serial port instead of the network.
- When waiting the GIF's frame delay, the server uses the first frame's delay for every frame.
- There are no automated tests.
- The project was written in January 2020 and has not changed since.

## Author

Henrik Ginnerup: firmware, protocol, desktop program and case design.
