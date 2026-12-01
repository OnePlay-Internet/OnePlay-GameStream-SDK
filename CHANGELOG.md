# Changelog

## 1.4.0

> **Binaries follow.** This header adds no new library functions, so it builds against the
> 1.3.0 library as it is. The new fields are filled in by the OnePlay platform, not your
> build.

- **New: `safeArea`** in `OpcSessionInfo` (`OpcInsets`: left, top, right, bottom). How far
  in from each edge a phone's camera cutout, rounded corners or gesture bar hides your
  picture, in pixels at your render resolution, letterboxing already accounted for. All
  zero means everything is visible. C++: `GetSafeArea()`.
- **New event: `OPC_EVENT_SAFE_AREA_CHANGED` (11)**, when `safeArea` moves.
- **New: `rttMs`**, the round trip from the server to the player's device in
  milliseconds. 0 means not known. It moves constantly and raises no event.
- **New: `sessionId`**, the play session's id for your logs and crash reports. Not a
  secret. Empty when nobody is connected.

Additive: `OpcSessionInfo` is still the same size (the new fields use reserved space), so
a game built against 1.0 to 1.3 keeps working unchanged. Such a game may now receive event
11, which, like any type it does not know, it should ignore. On a OnePlay server older
than 1.4 the new fields are zero or empty.

## 1.3.0

- **New: `SetVirtualCursorControlledByGamepad(bool)`**
  (`OpcSetVirtualCursorControlledByGamepad` in C). Call it with `true` when your game hides
  the Windows cursor and draws its own pointer that the player moves with a gamepad, and
  `false` when that pointer goes. The player's app is told a cursor is on screen and can
  show a controller player how to use it. The Windows cursor is not changed - that is still
  `SetCursorVisible()`. Exiting your game counts as `false`.
- Includes 1.2.1's fix: the library is linked against the newer MinGW runtime.

Additive: a game built against 1.0, 1.1 or 1.2 keeps working unchanged. On a OnePlay server
older than 1.3 the new call returns `OPC_OK` or `OPC_UNSUPPORTED` and does nothing.

## 1.2.0

- **New: `TerminateStream(reason)`** (`OpcTerminateStream` in C) ends the player's
  streaming session - for when the player quits your game. Check the new capability
  `OPC_CAP_TERMINATE_STREAM` (0x80) first; call `Shutdown()` before exiting.
- `Shutdown()` now waits up to 500 ms for requests already made to be sent.

Additive: a game built against 1.0 or 1.1 keeps working unchanged.

## 1.1.0

> The changes to existing calls below reach your game from the OnePlay platform itself, with
> no rebuild.

- **New: `SetCursorVisible(bool)`** (`OpcSetCursorVisible` in C) shows or hides the mouse
  cursor on the player's screen. On touch devices OnePlay hides the cursor; a game can now
  bring it back for a screen that wants a pointer, and hide it again. Your choice holds
  while your game runs, and the platform's own setting returns when it exits.
- A game built against 1.1 on a OnePlay server still running 1.0 keeps every other call;
  only `SetCursorVisible()` returns `OPC_UNSUPPORTED` there.
- **Fixed: `OpenVirtualKeyboard()` could stall your game for up to a second** when called
  repeatedly while the platform was busy. No SDK call writes to the platform on your
  thread any more, so a busy, hung or missing platform can never hold your game up.
- **`OpenVirtualKeyboard()`, `CloseVirtualKeyboard()`, `OpenUrl()` and
  `SetCursorVisible()` now always return `OPC_OK`**, instead of `OPC_UNSUPPORTED`,
  `OPC_INVALID_ARGUMENT` or `OPC_DISCONNECTED`. If your game branched on those results,
  check the capability (`OPC_CAP_VIRTUAL_KEYBOARD`, `OPC_CAP_OPEN_URL`) before calling
  instead. No rebuild needed: this comes with the platform's library.

Additive: a game built against 1.0 keeps working unchanged. Rebuild against the 1.1 header
and library only if you want the new call.

## 1.0.2

- **Fixed: `OpenVirtualKeyboard()`, `CloseVirtualKeyboard()` and `OpenUrl()` could freeze the
  calling thread.** On a session where nothing was changing, the call waited until the
  platform next sent an update, which could be never. They now return at once; if the
  platform does not take the request within a second, you get `OPC_DISCONNECTED` instead
  of a hang.
- Fixed: calling `Shutdown()` from inside your event handler crashed. It now works.
- Fixed: an app name or URL that is not valid UTF-8 crashed `Initialize()` / `OpenUrl()`.
- Fixed: a malformed message from the platform could crash the game. It is now ignored.
- `KEYBOARD_SHOWN` and `KEYBOARD_HIDDEN` now arrive on a live OnePlay session after your
  own `OpenVirtualKeyboard()` / `CloseVirtualKeyboard()`, as they already did on the mock
  host. (This part is a platform change; it needs no new library.)

No API or ABI change. Replace the library; you do not need to recompile.

## 1.0.1

- `Initialize()` now waits for the platform's first session snapshot before returning
  `OPC_OK`. Previously it returned as soon as the connection was open, so a game calling
  `GetSessionInfo()` on the next line could read an empty struct and conclude it was not
  streaming at all.
- `Initialize()` can now return `OPC_DISCONNECTED`, when the platform is reachable but
  does not answer within `connectTimeoutMs`. Treat it the same way as `OPC_NOT_ON_SERVER`.

No API or ABI change. Replace the library; you do not need to recompile.

## 1.0.0

First public release.

- Session information: device type, OS and version, client and server resolution,
  orientation, frame rate, bitrate, and a capability bitmask
- `inputMode` — whether the player is sending cursor or native touch input, observed rather
  than inferred from the device type
- `OpenVirtualKeyboard()` / `CloseVirtualKeyboard()` — raise and dismiss the on-screen
  keyboard on the player's device, with a target rectangle so it does not cover the field
- `OpenUrl()` — open a link in the browser on the player's device
- One event handler for the whole session: start and end, connection loss and resume,
  resolution and orientation changes, gamepads, keyboard shown and hidden
- Plain C API with a header-only C++ wrapper
- Static stub library, so a game that ships to machines without the runtime still starts
- Debug library with tracing through `OutputDebugString`
