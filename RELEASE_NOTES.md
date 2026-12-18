# EduMIPS64 version 1.5.0

Released on the 18th of December, 2026.

EduMIPS64 is a GPL MIPS64 Instruction Set Architecture (ISA) simulator and graphical debugger.

## Notes for this release

This is version 1.5.0 of EduMIPS64. Its codename is **Carrubazza**, in honor of the place
where one of the maintainers has finally moved.

This release brings two new simulator features and an important correctness fix to the desktop
(Swing), CLI and offline versions, together with seven months of web UI improvements that
web.edumips.org users have already been enjoying, and that now reach the Electron desktop app.

Once again, we want to thank Prof. Davide Patti (@davidepatti) from UniCT for his contributions
and bug reports. Thanks, Davide!

## Highlights

### Branch delay slot

EduMIPS64 can now simulate a branch delay slot, as described in Hennessy & Patterson. When the
new option is enabled, the instruction immediately following a branch or jump is always executed;
when it is disabled (the default), that instruction is squashed, exactly as in previous releases.
The option is available in the Swing UI (Main Settings tab) and in the web UI (Settings).

### Labels as data values

Integer data directives (`.byte`, `.word16`, `.word32`, `.word` and `.word64`) now accept a label
as their value: the assembler stores the address the label points to. Both data labels and
forward references to code labels work, which makes it possible to write jump tables.

### Correct logical immediates

`ANDI`, `ORI` and `XORI` now accept the full unsigned 16-bit immediate range (`0`–`65535`), as the
MIPS64 specification requires. Previously, common masks such as `65280` (`0xFF00`) were wrongly
rejected with an `IMMEDIATE_TOO_LARGE` error.

## Web UI and Electron app

The web UI, which is also what the Electron desktop app runs, received a large set of improvements:

- a full **Cycles** widget, showing which pipeline stage each instruction was in at every cycle,
  like the Swing Cycles window;
- a dedicated **Settings** dialog, a visual refresh with new light and dark themes, a Program menu
  and run controls that appear when relevant;
- **drag-and-drop** reordering of the dashboard cards, keyboard shortcuts for run controls (F2,
  F8, F9, F10, Esc), and editor contents that survive page reloads;
- more accurate statistics: the "Structural Stall" counter now includes divider, functional unit
  and EX stalls;
- several fixes: pipeline colors with an execution delay, theme-aware text and scrollbars, a
  full-size help dialog, and no more blank page when something goes wrong.

Under the hood, the web UI has been rewritten in TypeScript and now builds with Vite.

## Other changes

The Linux Electron app no longer fails with `Cannot GET /` on startup, the Chinese PDF manual is
now attached to the release, and the Snap package moved to the `core26` base. As usual, all
dependencies have been updated. See `CHANGELOG.md` for the full list of changes.

## The usual conclusion

If you find a bug, please open an issue on GitHub.
EduMIPS64 is hosted on GitHub: <www.github.com/EduMIPS64/edumips64>.

Our web site is <https://www.edumips.org>.
The web version of EduMIPS64 is available at <https://web.edumips.org>.
