# Blank Screen After Sleep — Diagnosis

**Date:** 2026-07-11
**System:** Kubuntu 24.04.4 LTS, kernel `6.17.0-35-generic`, KDE Plasma 5.27.12 (X11 session)
**GPU:** Intel Lunar Lake iGPU (`xe` kernel driver), Mesa 25.2.8

## Symptom

After waking the laptop from sleep, the screen is blank/black, but the system is
otherwise alive:
- Blind login works (typing the password blindly unlocks the session).
- Moving the mouse to the top-left hot corner shows the Present Windows
  (window overview) preview correctly.
- Moving the mouse away, the screen goes blank again.
- `Ctrl+Alt+F2/F3/F4` (switch to a TTY) does nothing.

## Root cause (confirmed live)

**KWin's OpenGL compositor is stuck presenting a stale/black frame after
resume.** It is not a GPU crash, a hung X server, or a signal/output problem —
X11 and the GPU are both fully functional; KWin just isn't repainting the
real desktop scene onto the screen.

Confirmed live on the affected system by forcing a full compositor
repaint via D-Bus (the same action bound to `Alt+Shift+F12`,
"Suspend Compositing"):

```sh
qdbus org.kde.KWin /Compositor org.kde.kwin.Compositing.suspend
qdbus org.kde.KWin /Compositor org.kde.kwin.Compositing.resume
```

**This immediately restored the screen.** That confirms the desktop, apps,
and window state were never lost — KWin's compositing pipeline just needed
to be kicked into repainting.

Why the hot corner "worked": the Present Windows effect forces its own
repaint/damage event when triggered, which briefly shows correct content.
Moving the mouse away lets KWin fall back to its normal paint path, which was
stuck on the stale frame, so it goes blank again.

## Why this happens: evidence trail

1. **Suspend mode is `s2idle` only** (`/sys/power/mem_sleep` shows
   `[s2idle]`, no `deep`/S3 available). This is expected for this generation
   of Intel silicon, but s2idle relies much more heavily on every driver
   correctly runtime-suspending/resuming its own state than legacy S3 sleep
   does — there's more surface area for a component (like the compositor's
   GL context/buffers) to come back in a bad state.

2. **A display hotplug/reconfiguration storm happens right after resume.**
   Journal logs (`kscreen_backend_launcher`, `plasmashell`) show the outputs
   (`eDP-1` internal, `DP-1` external monitor) being repeatedly
   connected/disconnected/reconfigured for several seconds after wake
   (~09:35:06–09:35:27 in today's resume at 09:31:45), before settling. This
   kind of rapid output reconfiguration right as the compositor is also
   trying to reinitialize its GL state after resume is a known trigger for
   KWin's X11/OpenGL backend losing track of which buffer is the current
   front buffer, i.e. this exact bug class.

3. **Ruled out: GPU/driver hang.** No `xe` driver errors, GPU resets, or
   hang/timeout messages anywhere in the current boot's kernel log. `glxinfo`
   returns instantly with a working direct-rendering context
   (`Mesa Intel(R) Graphics (LNL)`, OpenGL 4.6) — the GPU and driver are
   healthy.

4. **Ruled out: hung X server.** `Xorg` (PID 1641, on `vt2`) is idling
   normally (~3% CPU, sleeping, not stuck), and it is actively processing
   input (hence the hot corner works).

5. **Ruled out: keymap misconfiguration.** `Ctrl+Alt+F2` correctly maps to
   `XF86Switch_VT_2` in the X keymap (verified with `xmodmap -pke`), so the
   key combo itself is fine.

6. **Bleeding-edge stack increases the odds of hitting this bug.** This
   machine is running kernel 6.17 (far newer than Kubuntu 24.04's stock
   kernel) and Mesa 25.2 (also newer than stock 24.04's ~24.0), almost
   certainly because Lunar Lake is too new for 24.04's default kernel/driver
   stack to support at all. That means you're running the `xe` driver +
   KWin 5.27's X11/OpenGL compositor combination well outside the
   tested/validated LTS combo — this is exactly the kind of edge case where
   suspend/resume + hotplug races in the compositor haven't been fully
   shaken out yet.

## Why `Ctrl+Alt+F2` doesn't switch VTs

This is very likely the **same root cause**, not a separate bug. VT
switching on an X11 session is performed by the X server itself: it receives
the `XF86Switch_VT_2` key event, then must release DRM master and let the
kernel switch the console framebuffer, then reacquire it when you switch
back. If KWin/Xorg's DRM/KMS state is left inconsistent by the same
resume-time output-reconfiguration race described above, the VT-switch
request can silently fail to complete the modeset instead of erroring out
loudly — the key event is received (Xorg isn't hung), but the actual switch
never visibly happens.

This is consistent with: the compositor fix above (forcing a fresh
composite/modeset cycle) is the same kind of remedy that would also be
expected to unstick VT switching, since both symptoms trace back to KWin/DRM
state that never got cleanly reinitialized after resume.

## Immediate fix (already verified to work)

When the screen goes blank after waking:

```sh
qdbus org.kde.KWin /Compositor org.kde.kwin.Compositing.suspend
qdbus org.kde.KWin /Compositor org.kde.kwin.Compositing.resume
```

or equivalently, once you're logged in (even blind), press:

```
Alt+Shift+F12
```

twice in a row (toggles compositing off, then on again) — same effect,
no need for a terminal.

## Recommended longer-term fixes, in order of effort

1. **Keep the system fully updated** (`apt update && apt full-upgrade`) —
   given this is a very new laptop/GPU, kernel/Mesa/firmware point releases
   are actively fixing `xe` driver and resume bugs right now.

2. **Try a script/hook to auto-apply the workaround on every resume.** A
   `systemd-sleep` hook (`/lib/systemd/system-sleep/`) or a KDE
   "resume from suspend" script running the two `qdbus` commands above a
   second or two after resume would auto-heal the screen without you having
   to blind-type anything. I can write this for you if you'd like.

3. **Consider switching to a Wayland session.** This system currently only
   has the X11 Plasma session installed (`/usr/share/xsessions/plasma.desktop`;
   no `/usr/share/wayland-sessions` entries present). KWin's Wayland
   compositor handles output hotplug and GPU suspend/resume through atomic
   KMS much more robustly than the X11/OpenGL backend, and is the
   actively-developed path for exactly this class of bug. This would require
   installing `plasma-workspace-wayland` (or similar) and, ideally, moving to
   a Plasma 6 stack, since Plasma 5.27's Wayland session is also considerably
   less mature than X11 on this version.

4. **File/search upstream bug reports** against `xe` + KWin 5.27 resume
   hotplug handling — given the very new hardware, this may already be a
   known, tracked issue with a fix in progress.

## Notes / things not fully confirmed

- I could not inspect the exact stuck kernel/DRM call (`/proc/<pid>/stack`)
  because that requires root and a password prompt wasn't appropriate to ask
  for blind. The VT-switch explanation above is a strong inference from the
  evidence, not a certainty at the kernel-ioctl level.
- The external monitor hotplug storm is the most likely *trigger*, but it's
  possible the bug also occurs without an external monitor attached (pure
  internal-panel resume). Worth noting if it recurs when undocked.
