Alienware AW988 — driver + EQ without AWCC
Bring an Alienware AW988 fully back to life on Windows 10/11 — sound, EQ, mic — with no Alienware Command Center installed, and keep AWCC 6.0 out for good.
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6)
![Driver](https://img.shields.io/badge/driver-2.0.7-brightgreen)
![AWCC](https://img.shields.io/badge/AWCC-not%20required-success)
![License](https://img.shields.io/badge/license-MIT-blue)
> [!WARNING]
> **Do not let AWCC 6.0 install itself.** Once AWCC 6.0 lands, the AW988 driver and EQ stop working: the headset still plays, but the volume drops to a whisper and your EQ is gone. It arrives silently through Windows Update, Dell Update, SupportAssist or the Microsoft Store. Step 3 of this guide blocks those paths — **rerun it after every Windows feature update.**
Table of contents
Why this exists
What is in this repository
How it works
The AWCC 6.0 problem
Requirements
Installation
Restore the EQ
Block auto-updates
Verify
Hand it to an AI
Troubleshooting
Known limitations
Roadmap
Rollback
Disclaimer
Why this exists
As far as I know, the Alienware AW988 only works under AWCC 5.x. Now that AI tools are here, I wanted to find out whether the AW988 can work without AWCC at all.
So I took a very old build of the AW988 software — `AWHeadsetCenter_1.0.20` — and, with AI's help, got it installed on Windows 11. Then I went after the EQ: on a machine that still had AWCC, I pulled the equalizer data out of the registry and kept it as a plain `.reg` backup.
That gave me a working A build — a restorable pack that brings back the official 2.0.7 driver and my PUBG EQ on a freshly installed Windows, without AWCC anywhere on the machine.
It also does the other half of the job: it shuts down every Automatic path by which Dell/Alienware software could reinstall itself and upgrade the headset to AWCC 6.0.
What is in this repository
> **Draft note** — final file names are confirmed against the A build before publishing.
Path	What it is
`driver/`	Official AW988 driver 2.0.7 (DCH, signed)
`app/`	Legacy AWHeadsetCenter 1.0.20 — the UI and service that control the headset
`eq/pugb-eq.reg`	Equalizer backup, exported from an AWCC machine's registry
`scripts/`	Install, restore, block, verify and rollback scripts
How it works
Three independent pieces:
```text
AW988 (USB)
   │
   ├── Driver 2.0.7 (DCH APO, valid signature)
   │      └─► Windows sees a normal audio device with virtual 7.1
   │
   ├── AWHeadsetCenter 1.0.20
   │      └─► UI: EQ, mic, battery, sidetone — talks to the device directly
   │
   └── EQ table in the registry
          └─► read by the 2.0.7 controller at startup
```
Two things make this work:
The headset is a plain USB audio device. It plays sound with no Dell software at all — that is the safety net if everything else fails.
The EQ is not stored on the headset. It is a table of band values that the driver's controller reads from the registry and pushes to the device over USB. Back up the table, restore the table, and the EQ comes back on any machine.
The AWCC 6.0 problem
AWCC 6.0 is not an upgrade for this headset — it is a regression.
	With 2.0.x / legacy stack	After AWCC 6.0 installs
Volume	Normal	Very low — you have to max everything out
EQ	Works	Gone, and the sliders no longer reach the device
Workaround	—	Uninstall AWCC 6.0, reinstall the legacy stack from scratch
That is exactly why this repository spends as much effort on blocking updates as on installing drivers. Blocking is not paranoia; without it the pack silently undoes itself on some random Tuesday.
Requirements
Windows 10 or Windows 11, x64
Alienware AW988 headset
Administrator rights
No AWCC installed. The legacy installer detects AWCC and deliberately aborts.
Installation
Run everything from an elevated PowerShell in the repository root.
```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
```
Step 1 — confirm the hardware works before adding software.
Plug the headset in and play something. `Alienware AW988 Chat` and `Alienware AW988 Game` must appear under output devices, and audio must play. If there is no sound here, stop: the problem is hardware, not drivers.
Step 2 — install the driver and the control app.
```powershell
.\scripts\install.ps1
```
This installs driver 2.0.7 and AWHeadsetCenter 1.0.20, then starts the controller service. It refuses to continue if AWCC is detected, and it refuses to install a second driver package on top of an existing one.
Step 3 — restore the EQ. See Restore the EQ.
Step 4 — block auto-updates. See Block auto-updates. Do not skip this and do not postpone it.
Restore the EQ
The EQ lives in the registry. The backup in `eq/pugb-eq.reg` was exported from a machine where AWCC still worked, so it is a byte-for-byte copy of the table the driver reads.
```powershell
# 1. stop the controller so it does not overwrite the table while we import
Stop-Service <CONTROLLER_SERVICE_NAME> -Force

# 2. import the EQ table
reg import .\eq\pugb-eq.reg

# 3. start it again — it now reads the restored values
Start-Service <CONTROLLER_SERVICE_NAME>
```
Open Alienware Headset Center and switch to the equalizer page. The PUBG curve should already be there.
To keep your own preset instead, export it on a working machine and swap the file:
```powershell
reg export "<EQ_KEY_PATH>" my-eq.reg /y
```
> **TODO** — fill in `<CONTROLLER_SERVICE_NAME>` and `<EQ_KEY_PATH>` from the A build before publishing.
Block auto-updates
```powershell
.\scripts\block-updates.ps1        # apply
.\scripts\block-updates.ps1 -WhatIf # dry run, shows what would change
```
It does two separate things, and both are needed:
Blocks outbound network access for Dell/Alienware update executables — Win32 firewall rules, keyed by program path, so future copies of the same installers stay blocked.
Locks Windows Update driver pushes so that a "recommended" AW988 driver cannot be delivered as an update.
Then it writes a log. Rerun it after:
every Windows feature update,
every reinstall of the pack,
any time Dell software was installed and then removed.
Verify with `scripts/verify.ps1` — see Verify.
> **Note**
> Blocking only affects the vendor updaters. It does not touch Windows Defender,
> Windows Update in general, or your audio device's normal operation.
Verify
```powershell
.\scripts\verify.ps1
```
[ ] The device appears as `Alienware AW988 Chat` / `Alienware AW988 Game`
[ ] The active APO is the one from 2.0.7 — never two of them
[ ] EQ curve shows up in Headset Center
[ ] Audio plays at normal volume, no crackle
[ ] Microphone works
[ ] Virtual 7.1 works, if you use it
[ ] Battery level is reported
[ ] AWCC is not installed
[ ] Firewall block rules are present
[ ] Driver-push locks are present
Any failure here means do not proceed to "done". The table above is the acceptance gate.
Hand it to an AI
The whole point of this repository is that a person with a clean Windows and a headset should not have to understand any of the above. Paste this into your AI assistant, together with this README:
```text
You are helping me restore an Alienware AW988 headset on a clean Windows 10/11 machine.
Read README.md in this repository completely before doing anything, and follow it.

Goal: driver 2.0.7 + Headset Center 1.0.20 installed, my PUBG EQ restored from
eq/pugb-eq.reg, and every Alienware/Dell auto-update path blocked so AWCC 6.0
can never install itself.

Hard rules:
1. Never install AWCC. If it appears anywhere, stop and tell me.
2. Never disable driver signature enforcement, test signing, or HVCI.
3. Install exactly one driver package. Two APO sets on one machine break audio.
4. After every step, run the check from the README and show me the real output.
5. Never invent a registry path or a service name — read them from the pack.
6. If a step fails, stop and quote the README section that covers that failure.

Work step by step. Before each write to the system, say what you are about to change.
At the end, report: what was installed, whether verify passed, and what still needs a reboot.
```
If you use a coding agent that reads repository instructions automatically, copy that block into an `AGENTS.md` at the repository root and it will pick it up on its own.
Troubleshooting
Symptom	Cause	Fix
`Plug in the device in the USB port and restart the installation`	Headset not connected during setup	Reconnect USB, rerun the installer
Installer mentions AWCC and stops	AWCC or its leftovers are still on the system	Uninstall AWCC, reboot, rerun
Driver step fails with `0x800B0100` / `0x800B0101` / `0xE0000247`	2018-era driver catalog has expired	Use the 2.0.7 package — it is properly signed
UI opens but no device	Controller service is not running	Start the service, reboot
No sound after install	APO chain broken, or two driver sets fighting	Remove the device in Device Manager with its driver, replug, reinstall
Sound is very quiet, EQ useless	AWCC 6.0 got installed	Uninstall it, reinstall the legacy stack, then rerun `block-updates.ps1`
EQ came back but sliders do nothing	Table imported while the service was running	Stop service, import again, start service
Known limitations
RGB lighting does not work. The lighting module needs AWCC's AlienFX core; without AWCC it has nothing to talk to. Audio, EQ and mic are unaffected.
One driver set only. The legacy packages ship different APOs (`AWHeadsetCenterapo.dll` vs `AWHeadsetapo.dll`, different CLSIDs). Installing both makes them fight; audio wins or loses depending on install order.
The EQ is restored, not edited. This pack replays a saved curve. Changing the curve by hand is the next project — see Roadmap.
Do not disable driver signature enforcement or HVCI to force an old driver in. That trades a working audio device for a weakened system.
Roadmap
[x] Driver + control app on a clean Windows, no AWCC
[x] EQ recovered from the AWCC registry and restorable
[x] Auto-update paths blocked so AWCC 6.0 cannot land
[ ] Editing EQ by hand after restoring — adjusting bands live instead of replaying a saved table, likely with a small third-party tool. Not designed yet.
Rollback
> **TODO** — describe how to undo each step: remove the driver, uninstall Headset Center, remove the firewall rules, restore the driver-push policy.
Disclaimer
Not affiliated with, endorsed by, or supported by Dell or Alienware. "Alienware" and "AW988" are trademarks of their respective owners.
Everything here was tested on my own machine, for my own headset. Installing outdated drivers is not a supported configuration and can leave your system in a state you have to repair by hand — proceed at your own risk.
No Dell binaries are redistributed in this repository; download the driver and the control app from Dell. The scripts, the EQ backup and this documentation are MIT-licensed.
Credits
The AI assistants that read the installers, the logs and the driver packages with me.
Everyone who documented AW988 quirks in forums before this existed.
