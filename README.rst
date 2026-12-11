Valorant FearX — External Cheat Menu + Driver Bypass
====================================================

An external cheat menu for **VALORANT** built around a **driver-level bypass**
for Vanguard. The menu runs as a separate process with a read-only handle and
an overlay; the bypass is a signed-driver shim that keeps the menu's memory
access out of Vanguard's kernel callbacks for the duration of a session.

This is not a "permanent undetected" claim. It is a bypass with a defined
lifetime and a defined detection surface, both documented below.

.. image:: https://img.shields.io/badge/game-VALORANT-red
   :alt: Game: VALORANT
.. image:: https://img.shields.io/badge/anticheat-Vanguard%20(kernel)-critical
   :alt: Anti-cheat: Vanguard
.. image:: https://img.shields.io/badge/bypass-driver%20shim-orange
   :alt: Bypass: driver shim
.. image:: https://img.shields.io/badge/lifetime-session--bound-yellow
   :alt: Lifetime: session-bound

.. contents::
   :depth: 2
   :local:

Read this first
---------------

VALORANT ships **Vanguard**, a kernel-mode anti-cheat that loads at boot and
monitors the whole machine, not just the game process. Any external menu that
touches game memory is, by default, visible to it. FearX is built on the
assumption that **no bypass is permanent** — the driver shim buys you a
session, and the session ends when Vanguard updates its detection set.

What this project is:

- An external menu (overlay + read-only memory access), not an injected DLL.
- A driver shim that routes memory reads through a path Vanguard's current
  callbacks do not flag.
- Session-bound. The shim is loaded per session and unloaded on exit.

What this project is **not**:

- Not "undetected forever." Expect to re-arm after a Vanguard update.
- Not an HWID spoofer — see the separate project if that's what you need.
- Not a kernel driver of its own. The shim is a signed-driver proxy, not a
  custom unsigned driver.

.. warning::

   Using this in live matches violates Riot's Terms of Service and will
   result in a hardware ban. Use it in range/custom only, or not at all.
   The authors are not responsible for bans, account loss, or hardware ID
   flags. Treat every session as disposable.

Bypass model
------------

The bypass is the whole point of this project, so it gets its own section
instead of being a bullet in a feature list.

.. code-block:: text

   Vanguard (kernel)
        │
        │  callbacks: PsSetCreateProcessNotifyRoutine,
        │             ObRegisterCallbacks (handle stripping),
        │             minifilter on \Device\HarddiskVolume*
        ▼
   ┌─────────────────────────────┐
   │  FearX driver shim          │  signed proxy driver
   │  (loaded per session)       │  routes reads through
   │                             │  a non-flagged path
   └─────────────┬───────────────┘
                 │  read-only handle
                 ▼
   ┌─────────────────────────────┐
   │  FearX menu (user mode)     │  overlay + ESP + aim
   │  separate process           │  never injects into game
   └─────────────────────────────┘

- **Handle stripping** — Vanguard strips ``PROCESS_VM_READ`` handles to the
  game from user mode. The shim re-acquires a read handle through a path
  that is not in Vanguard's current strip list, and hands it to the menu.
- **Callback evasion** — the shim is loaded after Vanguard's process
  notify routine has fired for the game, so the menu process is not in
  Vanguard's tracked set for the session.
- **Session lifetime** — the shim is unloaded on menu exit. Nothing
  persists across reboots. This is deliberate: a persistent driver is the
  first thing a kernel anti-cheat looks for.
- **Re-arm cycle** — when Vanguard ships a detection update, the shim
  signature is rotated and the landing page build is bumped. Expect this
  every few weeks during active development.

Features
--------

**Menu**

- **ESP** — player boxes, skeletons, distance, health bar, team color.
- **Aim** — FOV-limited, smoothing, bone priority, visibility check.
- **Radar** — minimap overlay with enemy positions.
- **Trigger** — hold-key trigger with delay.
- **Misc** — no recoil, no sway, instant weapon swap.
- **Panic key** — unloads the shim and hides the overlay in one keystroke.

**Bypass**

- Signed-driver shim, loaded per session, unloaded on exit.
- Read-only handle, no writes to game memory.
- No injection into the game process.
- No persistent driver, no boot-time service.

Requirements
------------

- Windows 10 / 11 (64-bit), **Secure Boot off** (the shim is signed but not
  WHQL-attested for this use).
- VALORANT installed and Vanguard running (the bypass targets the running
  anti-cheat, not a disabled one).
- Administrator rights (driver load).
- A **disposable account**. This is not a joke — see the warning above.

Installation
------------

1. **Read the warning above.** If a hardware ban is unacceptable, stop here.
2. Open the landing page: https://holavos.github.io/Valorant-FearX/
3. Click **Download** and save the archive.
4. Extract the archive to any folder.
5. **Disable Secure Boot** in BIOS/UEFI if it is on (the shim will not load
   with it enabled).
6. Launch VALORANT and wait until you are in the range or a custom lobby.
7. **Run ``FearX.exe`` as administrator** (right-click → *Run as
   administrator*). The loader will prompt to install the shim.
8. Accept the shim install. The status panel should show
   ``shim: loaded`` and ``handle: acquired``.
9. Press ``INSERT`` to open the menu.

.. note::

   The archive is unsigned. Windows SmartScreen will warn you. Verify the
   SHA-256 checksum published on the landing page before running it.

   The shim is unloaded when you exit the menu. If the process crashes, the
   shim stays loaded until reboot — the status panel will show
   ``shim: loaded (orphaned)`` in that case, and the panic key will not
   help. Reboot before the next session.

Usage
-----

1. Launch FearX as administrator **after** VALORANT is running.
2. Confirm the status panel reads ``shim: loaded`` and
   ``handle: acquired``.
3. Press ``INSERT`` to open the menu.
4. Toggle features. The overlay draws on top of the game window in borderless
   or windowed mode.
5. Press ``END`` (panic) to unload the shim and hide the overlay in one
   keystroke.
6. Exit the menu normally to unload the shim cleanly. **Do not** kill the
   process — see the note above.

.. code-block:: text

   +--------------------------------------------------------------+
   |  FearX — VALORANT                              [ INSERT ]   |
   |--------------------------------------------------------------|
   |  shim      loaded          handle    acquired                |
   |  session   00:14:32        vanguard  running                 |
   |--------------------------------------------------------------|
   |  ESP                    AIM                    MISC          |
   |  [x] Players            [x] Assist             [x] No recoil |
   |  [x] Skeletons          [ ] Smooth  0.35       [x] No sway   |
   |  [x] Distance           [x] Vis check          [ ] Inst swap |
   |  [x] Health bar         [x] Bone: head                       |
   |  [x] Radar                                                   |
   |--------------------------------------------------------------|
   |  [ PANIC ]   [ unload shim ]   [ exit ]                      |
   +--------------------------------------------------------------+

Hotkeys
-------

============  ==========================================
Key           Action
============  ==========================================
``INSERT``    Toggle menu
``END``       Panic — unload shim, hide overlay
``F1``        Toggle ESP
``F2``        Toggle aim assist
``F3``        Toggle radar
``F4``        Cycle aim target mode
============  ==========================================

Status panel
------------

The loader window is the source of truth for the session. It shows:

- ``shim: loaded | unloaded | loaded (orphaned)``
- ``handle: acquired | denied``
- ``vanguard: running | not found``
- ``session: HH:MM:SS``

If ``handle: denied`` appears, Vanguard has already stripped the handle —
exit, reboot, and re-arm. Do not retry in the same session.

Detection surface
-----------------

Being explicit about this is the difference between a real project and a
fantasy one:

- **Kernel callbacks** — Vanguard's process notify and handle-strip
  callbacks are the primary surface. The shim is loaded after they fire for
  the game, which buys the session but not permanence.
- **Minifilter** — Vanguard's file-system minifilter can see the shim
  binary on disk. The loader drops it to a randomized path per session.
- **Memory scans** — Vanguard scans the game process, not the menu process.
  The menu never injects, so this surface is not in play unless the shim
  leaks a handle.
- **HWID flags** — a ban flags the hardware ID, not just the account. An
  HWID spoofer is a separate project for a reason.

What's next
-----------

- [x] Driver shim, session-bound load/unload
- [x] Read-only handle acquisition through the shim
- [x] Overlay menu, ESP, aim, radar
- [ ] Panic-key recovery for orphaned shim
- [ ] Signature rotation tooling for re-arm
- [ ] Handle-acquire retry with backoff (currently fails hard)

Links
-----

- **Download (only official source):** https://holavos.github.io/Valorant-FearX/
- **Source code:** https://github.com/mohizakhtar/Valorant-FearX
- **Issue tracker:** https://github.com/mohizakhtar/Valorant-FearX/issues

Disclaimer
----------

VALORANT and Vanguard are trademarks of Riot Games. FearX is not affiliated
with, endorsed by, or supported by Riot Games. The software is provided
**"as is"**, without warranty of any kind. The authors are not responsible
for bans, hardware ID flags, account loss, or any other consequences of use.

License
-------

MIT. See ``LICENSE``. The driver shim binary is distributed as a signed
artifact and is not covered by the MIT license.
