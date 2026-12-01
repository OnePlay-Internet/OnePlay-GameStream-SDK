# OnePlay GameStream SDK

A small library your game links against so it can tell what device the player is really on,
and ask the platform to do things the game cannot do itself.

When a game runs on a cloud gaming host it renders on a server and the video is streamed to
the player's phone, tablet, TV, browser or laptop. The game sees an ordinary Windows
desktop, so on its own it cannot tell a phone from a television, and it has no way to raise
a phone's on-screen keyboard. This SDK answers those questions.

**Version 1.4.0** · Windows x64 · C and C++

---

## What it gives you

| | |
|---|---|
| **Am I streaming?** | Whether a player is connected right now |
| **Who is playing?** | Device type, OS, screen resolution, orientation, frame rate, bitrate, and what inputs they have |
| **Show a keyboard** | Raises the on-screen keyboard on the player's own device |
| **Open a link** | Opens a URL in the browser on the player's device |
| **Keep the HUD visible** | How far in from each edge a phone's camera cutout or gesture bar hides your picture |
| **Network and support** | Round trip time to the player, and a session id for your logs |
| **Tell me when things change** | One event handler for the whole session |

---

## Getting started

```cpp
#include "opc_gamingsdk.h"

// Once, at startup. OPC_NOT_ON_SERVER simply means "not streaming" - it is
// what most of your players will get, and it is not an error.
opc::GamingSdk::Initialize("YourGame");

// Wherever you branch on the player's device.
const OpcSessionInfo info = opc::GamingSdk::GetSessionInfo();

if (info.capabilities & OPC_CAP_TV_SCREEN) {
    UseTenFootUI();
}

if (!(info.capabilities & OPC_CAP_PHYSICAL_KEYBOARD)) {
    HideKeyboardShortcutHints();
}

// Once, at shutdown.
opc::GamingSdk::Shutdown();
```

Both a plain C API and a header-only C++ wrapper are provided. The wrapper adds nothing to
the binary; it fills in the `structSize` fields for you.

### Text entry on a touch device

```cpp
// When one of your text fields gains focus:
if (opc::GamingSdk::Has(OPC_CAP_VIRTUAL_KEYBOARD)) {
    const OpcRect field { x, y, width, height };   // your render resolution
    opc::GamingSdk::OpenVirtualKeyboard(field, OPC_KEYBOARD_EMAIL);   // TEXT, NUMBER or EMAIL
}

// When it loses focus, or the player submits:
opc::GamingSdk::CloseVirtualKeyboard();
```

- **What the player types arrives as ordinary key input** — no special handling needed.
- **Pass the field rectangle.** On a phone the keyboard covers the lower third of the
  screen, which is where a text field usually is; the rectangle lets the player's device
  move the view so the keyboard does not cover the field it was raised for.
- **The hint picks the layout** (letters, number pad, email). Some players' devices ignore
  it and show a plain keyboard, so still validate what you receive.
- **Close it yourself** when the field loses focus. Nothing closes it for you.
- **You own the keyboard.** While your game is connected, the platform does not raise a
  keyboard on its own when your text fields get focus, so call `OpenVirtualKeyboard()`
  for every field that needs one.
- **Without `OPC_CAP_VIRTUAL_KEYBOARD`** no keyboard appears - and the call still returns
  `OPC_OK`, as every request does. Check the capability before calling: the player's
  device has no way to show one, so do not leave them on a field they cannot type into.
  Skip it, or offer another way to enter the value.
- **Events:** your own `OpenVirtualKeyboard()` produces `OPC_EVENT_KEYBOARD_SHOWN` and
  `CloseVirtualKeyboard()` produces `OPC_EVENT_KEYBOARD_HIDDEN`. A player can also dismiss
  the keyboard themselves, and today your game is **not** told when they do — so never
  assume it is still up. Let a tap on the field raise it again.

### Opening a link on the player's device

For anything the player has to finish outside the game — linking an account, a purchase,
a support page. Opening it on the server would put the page on a machine the player cannot
reach; this opens it on their phone, TV or computer.

```cpp
const char* url = "https://example.com/link-account";

if (opc::GamingSdk::Has(OPC_CAP_OPEN_URL)) {
    opc::GamingSdk::OpenUrl(url);
}

// Either way, also show the link in the game (as text or a QR code).
ShowLinkOnScreen(url);
```

- **Check `OPC_CAP_OPEN_URL` each time** you are about to open a link. It is set only when
  the player's app can open links, and it can change during a session. Without it nothing
  is sent, though `OpenUrl()` still returns `OPC_OK`.
- **`http://` or `https://` only, at most 2048 bytes, no control characters.** Anything
  else is dropped, not sent.
- **`OPC_OK` means the platform took the request — not that the page opened.** Nothing
  reports back from the player's device, and they may dismiss it. Never make progress
  depend on the link having been opened, and keep the on-screen fallback.
- **The link opens on the player's device**, so it must be reachable from the internet —
  no `localhost`, LAN addresses or file paths.

### Showing and hiding the cursor

On touch devices OnePlay hides the Windows cursor, because a finger needs no pointer. When a
screen in your game does want one — a menu driven by a gamepad, a map you pan with a mouse —
ask for it back, and hide it again when you leave:

```cpp
void OnEnterMenu()     { opc::GamingSdk::SetCursorVisible(true);  }
void OnEnterGameplay() { opc::GamingSdk::SetCursorVisible(false); }
```

- **No capability to check.** The platform does this on the server's own screen, so it
  works for every player, whatever their device or app.
- **Your choice wins for as long as your game runs.** When it exits — or calls
  `Shutdown()`, or crashes — the platform's own setting comes back.
- **Call it when what you want changes**, not every frame.
- **It acts on the Windows cursors** — arrow, I-beam, hand and the rest. A cursor your game
  draws itself (its own `HCURSOR` or a sprite) is still yours to show and hide.
- On a OnePlay server older than SDK 1.1 this returns `OPC_UNSUPPORTED` and does nothing.
  Everything else in the SDK keeps working.

### A pointer your game draws for the gamepad

If your game hides the Windows cursor and draws its own pointer that the player steers with
a stick, say when it appears and when it goes:

```cpp
void OnVirtualPointerShown()  { opc::GamingSdk::SetVirtualCursorControlledByGamepad(true);  }
void OnVirtualPointerHidden() { opc::GamingSdk::SetVirtualCursorControlledByGamepad(false); }
```

- **Nothing changes on the server.** The Windows cursor stays as it is; this only tells the
  player's app that a cursor is on screen, so a TV app can show a controller player how to
  move it.
- **No capability to check**, and it always returns `OPC_OK`. Call it when the state
  changes, not every frame. Exiting your game counts as `false`.
- On a OnePlay server older than SDK 1.3 it does nothing.

### Ending the session when the player quits

When the player chooses "Quit" in your game, take them out of the stream instead of leaving
them on a desktop:

```cpp
void OnPlayerQuit() {
    if (opc::GamingSdk::Has(OPC_CAP_TERMINATE_STREAM)) {
        opc::GamingSdk::TerminateStream("Thanks for playing");
    } else {
        ShowMessage("You can leave from the OnePlay menu.");   // the player's app cannot do it
    }
    opc::GamingSdk::Shutdown();   // waits briefly for the request to go out
    // ...then exit as you normally would
}
```

- **Check `OPC_CAP_TERMINATE_STREAM`.** It is set when the player's app can end the session
  for you. Without it nothing happens - like every request, the call still returns `OPC_OK`.
- **Call `Shutdown()` before you exit.** It waits up to half a second for the request to be
  sent, so quitting straight after cannot lose it.
- **The reason is optional**, at most 256 bytes of UTF-8. The player's app may show it.
- **Nothing reports back.** Do not wait for the stream to end; carry on quitting.

### Keeping your HUD clear of a phone's cutout

On a phone, part of your picture can sit under the camera cutout, a rounded corner or the
gesture bar. `safeArea` says how much, per edge:

```cpp
const OpcInsets safe = opc::GamingSdk::GetSafeArea();   // or GetSessionInfo().safeArea

// Lay out your HUD inside this rectangle.
const int left   = safe.left;
const int top    = safe.top;
const int right  = info.serverResolution.width  - safe.right;
const int bottom = info.serverResolution.height - safe.bottom;
```

- **Pixels at your own render resolution** (`serverResolution`), ready to use as they are.
- **Letterboxing is already accounted for.** A cutout over a black bar gives 0 on that
  edge, because nothing of yours is under it.
- **All zero is the normal case**: desktop, TV and browser players, and phone apps that do
  not report it yet. Laying out for zero gives you the layout you have today.
- **`OPC_EVENT_SAFE_AREA_CHANGED`** fires when it moves (the phone rotates, a foldable
  opens). Re-read `safeArea` then.

### Round trip time and session id

```cpp
const OpcSessionInfo info = opc::GamingSdk::GetSessionInfo();

if (info.rttMs > 0) {
    ShowPing(Smooth(info.rttMs));   // moves all the time; smooth before showing it
}

LogToCrashReporter("oneplay_session", info.sessionId);   // empty when nobody is connected
```

- **`rttMs`** is the round trip from the server to the player's device, in milliseconds.
  0 means not known. It raises no event: read it when you need it.
- **`sessionId`** names the play session to OnePlay. Put it in your logs and crash reports
  and quote it to OnePlay support. It is not a secret and not the player's identity. It is
  empty when nobody is connected, and can be empty during a session too.
- On a OnePlay server older than 1.4 all three are zero or empty.

### Reacting to changes

```cpp
static void OPC_CALL OnStreamEvent(const OpcEvent* event, void* context)
{
    // Called on an SDK thread. Copy what you need, hand it off, return.
    switch (event->type)
    {
    case OPC_EVENT_RESOLUTION_CHANGED:
        static_cast<YourGame*>(context)->PostToGameThread(
            RelayoutRequest{ event->session->clientResolution });
        break;

    case OPC_EVENT_SESSION_ENDING:
        static_cast<YourGame*>(context)->PostToGameThread(SaveRequest{});
        break;

    default:
        break;    // correct - see below
    }
}

opc::GamingSdk::RegisterStreamEventCallback(&OnStreamEvent, this);
```

Entirely optional. `GetSessionInfo()` is a local read with no lock and no allocation, so
polling it whenever suits you is equally valid.

---

## Four things to know

**1. It must be safe when not streaming.** The same binary ships to players on their own
machines. There, `Initialize()` returns `OPC_NOT_ON_SERVER`, every call returns a benign
default, and nothing connects, loads or allocates. Treat it as a normal outcome, not an
error to log loudly.

**2. Nothing runs per frame.** There is no tick, no pump, no polling requirement. Your
frame loop is untouched.

**3. Event handlers run on an SDK thread.** Copy what you need, post it to your own thread,
and return. Do not block, and do not touch engine objects from inside one. Handlers fire
only when something happens — a handful of times across a whole session, never on a timer.

**4. Ignore event types you do not recognise.** New ones are added over time and a shipped
game receives them without being rebuilt. A `default:` case that does nothing is correct.

---

## Zero always means "not known"

Every enum reserves `0` for "we were not told", and every string field is empty rather than
guessed. `OPC_CLIENT_UNKNOWN` does **not** mean "PC" — it means nobody said.

This is deliberate. A game branching on the device needs to tell a real answer from a
missing one, so the SDK never substitutes a plausible-looking default.

---

## Capabilities versus input mode

Two different questions, and the distinction matters:

| | Answers |
|---|---|
| `OPC_CAP_NATIVE_TOUCH` | the player **could** send touch |
| `info.inputMode` | what they **are** sending, right now |

A phone whose owner has selected trackpad mode has every touch capability and sends
*mouse* input. `inputMode` reports `OPC_INPUT_CURSOR`, which is what your game will
actually receive.

Branch on capabilities for what to **offer**, and on `inputMode` for how to **interpret**
what arrives.

---

## API summary

| Function | Purpose |
|---|---|
| `Initialize(appName)` | Connect. Call once at startup |
| `Shutdown()` | Release everything. Call once at exit |
| `IsRunningOnOnePlayServer()` | True while a player is connected and playing |
| `GetSessionInfo()` | Everything about the session, in one struct |
| `GetPlatformType()` | Shorthand for the device type |
| `GetInputMode()` | Shorthand for what the player is sending |
| `Has(capability)` | Shorthand: is this `OPC_CAP_*` bit set right now? |
| `OpenVirtualKeyboard(rect, hint)` | Show the player's on-screen keyboard. Check `OPC_CAP_VIRTUAL_KEYBOARD` first |
| `CloseVirtualKeyboard()` | Hide it again |
| `OpenUrl(url)` | Open a link on the player's device. Check `OPC_CAP_OPEN_URL` first. `http`/`https`, max 2048 bytes |
| `SetCursorVisible(visible)` | Show or hide the cursor on the player's screen. Since 1.1 |
| `TerminateStream(reason)` | End the player's session, e.g. when they quit. Check `OPC_CAP_TERMINATE_STREAM` first. Since 1.2 |
| `SetVirtualCursorControlledByGamepad(controlled)` | Tell the player's app your game is drawing a gamepad-driven pointer of its own. Since 1.3 |
| `GetSafeArea()` | Shorthand for `GetSessionInfo().safeArea`: edges to keep your UI clear of. Since 1.4 |
| `RegisterStreamEventCallback(cb, ctx)` | One handler for every session event |
| `UnregisterStreamEventCallback()` | Stop delivery |

Every enum, with its numeric values, is documented at the top of
[`include/opc_gamingsdk.h`](include/opc_gamingsdk.h).

---

## Linking

```
include/opc_gamingsdk.h      the only header you include
lib/x64/opc_gamingsdk.lib    link against this
lib/x64/opc_gamingsdk_d.lib  the same library with symbols and tracing
bin/x64/opc_gamingsdk.dll    the runtime
tools/opc_mock_host.exe      a stand-in host for testing on your own machine
tools/opc_sample.exe         a worked example of the whole API
```

This repository carries the header and the documentation. The libraries, the runtime and
the tools are in a zip attached to each release on the
[Releases page](https://github.com/OnePlay-Internet/OnePlay-GameStream-SDK/releases).

**Do not ship `opc_gamingsdk.dll` with your game.** OnePlay servers provide the runtime and
tell the library where it is; the copy in the zip is there so you can test locally with the
mock host and the sample.

`opc_gamingsdk.lib` is a **static library, not an import library**. It loads the runtime on
first use, so a machine without it simply reports "not streaming" rather than failing to
start your game. Do not replace it with an import library.

Link `opc_gamingsdk_d.lib` in debug configurations. It is the same code with symbols and
tracing through `OutputDebugString` — visible in your debugger's output window, never
written to a file:

```
[opc_gamingsdk] loaded opc_gamingsdk.dll
[opc_gamingsdk] all 15 exports bound
[opc_gamingsdk] Initialize -> OPC_OK
```

---

## Compatibility

The header is a stable ABI. Enum values and struct layouts are only ever appended to —
never renumbered, never reordered, never removed — so a game built against 1.0.0 keeps
working against later runtimes without being rebuilt.

Structs are size-prefixed. Set `structSize` before passing one in; the C++ wrapper does it
for you.

---

## Testing without a host

`tools/opc_mock_host.exe` in the release zip speaks the same protocol as a OnePlay server,
on an ordinary desktop with no server involved. Run it, then run your game (or
`tools/opc_sample.exe`) with `opc_gamingsdk.dll` next to it. The mock prints every request
it receives, so you can check the rectangle or URL you sent is the one that arrived.

It can also reach states a real session cannot be put into on demand — rotating a phone,
resizing a screen, connecting a gamepad, turning a capability off, switching to a browser
player, ending a session — which are the paths a game is most likely to get wrong. Its keys
are listed when it starts and in the `README.md` inside the zip. Apart from a player
dismissing the keyboard (which a real session cannot report yet, see above), what works
against the mock works the same on a real session.

`opc_sample.exe --open-url https://example.com` sends one link and exits, which is a quick
way to check `OpenUrl()` end to end. `opc_sample.exe --cursor hide` hides the cursor for a
minute; the mock prints the request but leaves your own cursor alone.

---

## License

Apache License 2.0. See [LICENSE](LICENSE).
