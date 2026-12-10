# piano-midi-reader-windows

Reads notes from a USB piano keyboard on Windows and plays them straight back through the system's MIDI synthesiser, so a keyboard with no speakers of its own can be heard through the PC. A single C file using the Windows multimedia (WinMM) MIDI API. The project was previously called `fluffy-system`.

## How it works

`main.c` (about 90 lines):

1. Opens the default MIDI output (`MIDI_MAPPER`).
2. Opens the first MIDI input device (device 0) with a callback and starts it.
3. In the callback, each Note On message is printed and re-sent to the output with the same note number and velocity; each Note Off (or Note On with velocity 0) is printed and re-sent as a Note Off.
4. Waits for Enter, then stops and closes both devices.

```c
if ((status & 0xF0) == 0x90 && data2 > 0)
{
    printf("Note On - Note: %d, Velocity: %d\n", (int)data1, (int)data2);
    noteOn(hMidiOut, data1, data2);
}
```

## Requirements

- Windows
- GCC for Windows (MinGW-w64 or similar)
- A MIDI keyboard connected before the program starts

## Usage

1. Build

```
gcc -std=c11 -O3 -D_WIN32 main.c -o test.exe -lwinmm
```

2. Run `test.exe`, play, and press Enter to quit.

## Limitations

- Always uses the first MIDI input device; there is no device selection.
- Only Note On and Note Off are handled. Pedals, pitch bend and other controller messages are ignored.
- Notes are always sent on MIDI channel 1 with the default instrument.

## Todo

- Add functionality for the pedals.
- Look into latency.

## Licence

MIT, see `LICENSE`.
