# sunshine-ps5-prototype

Standalone Windows prototype for a virtual DualSense (PS5) HID device.

**Purpose:** Phase 1 of the `sunshine_ps5` project — prove we can create a virtual HID device on Windows that:

- Reports as VID `0x054C` / PID `0x0CE6` (genuine DualSense).
- Uses the real DualSense HID report descriptor (sourced from `inputtino`'s `ps5_rdesc`).
- Is recognized by Windows / Steam / games as a real DualSense, not a DS4 or generic gamepad.
- Accepts input injection (buttons, sticks, gyro) and receives output reports (rumble, trigger effects, LED).

If this prototype works, the HID layer gets ported into Sunshine's Windows input backend (Phase 2). If it doesn't, the whole project fails cheaply before touching Sunshine.

## Status

Not started. Backend choice (WinUHid vs HIDMaestro vs other) is still open.

## Not in scope

- Streaming. Networking. Moonlight protocol. Sunshine integration. Those come in Phase 2 against the `aybarsyazici/Sunshine` fork.
- Linux / macOS — Windows-only by design.

## References

- Linux reference: `LizardByte/Sunshine` + `games-on-whales/inputtino` (`src/uhid/joypad_ps5.cpp`, `src/uhid/include/uhid/ps5.hpp`).
- HID report descriptor and feature-report blobs (`ps5_rdesc`, calibration, pairing, firmware) are reusable verbatim from `inputtino`.
