# EduMIPS64 ChangeLog

## 1.5.0 (18/12/2026) - Carrubazza

### Added

- Optional branch delay slot mode, as described in Hennessy & Patterson. When
  enabled, the instruction immediately following a branch or jump is always
  executed; otherwise it is squashed (the existing behavior). Exposed in both
  the Swing UI (Main Settings tab) and the Web UI (General Settings).
- Web UI now has keyboard shortcuts for run-control actions: F2 (Load), F8
  (Run All / Pause), F9 (Single Step), F10 (Multi Step), Esc (Stop). Shortcuts
  are shown in button tooltips and documented in a new "Shortcuts" tab in the
  Help dialog. (Issue #1706)
- Integer data directives (`.byte`, `.word16`, `.word32`, `.word` and
  `.word64`) now accept a label as their value. The assembler stores the memory
  address the label points to, resolving both data labels and forward code
  labels (e.g. for jump tables). (Issue #1643)
- Web UI now persists the editor's program contents in the browser's local
  storage, so your code survives page reloads. Also added a new "Restore default
  sample" button to reset the editor back to the bundled sample program.
  (@Copilot, PR #1736)
- Web UI: full Cycles widget, a temporal instruction-vs-cycle diagram that
  mirrors the Swing Cycles window. (PR #1940)
- Web UI: settings moved into a dedicated Settings dialog (gear button), with
  UI, CPU, Execution and Cache tabs, replacing the inline accordions. (PR #1933)
- Web UI: drag-and-drop reordering of the dashboard cards (Stats, Pipeline,
  Registers, Memory, Standard Output), with the layout persisted across visits
  and keyboard reordering support. (PR #1961)
- Web UI: browse and open previous versions of the web UI from the About tab.
  (PR #1831)
- Web UI: editor pipeline highlights now use the configurable pipeline stage
  colors. (PR #1884)
- Web UI: error boundary, loading screen and runtime-error dialog, so worker or
  rendering failures no longer leave a blank page. The loading screen uses the
  desktop splash screen artwork. (PRs #1911, #1936)

### Fixed

- `ANDI`, `ORI` and `XORI` now accept the full unsigned 16-bit immediate range
  (`0`–`65535`), matching the MIPS64 zero-extended immediate semantics.
  Previously, decimal immediates in `32768`–`65535` (e.g. the mask `65280` /
  `0xFF00`) were wrongly rejected with an `IMMEDIATE_TOO_LARGE` error.
  (Issue #1822)
- Web UI Cache Configuration panel no longer loses focus after each keystroke,
  making input fields much easier to edit. (@davidepatti, PR #1804)
- Web UI "Structural Stall" counter now includes divider, functional unit and
  EX stalls, not only memory stalls. (Issue #1818)
- Web UI pipeline colors now update on every cycle when an execution delay is
  set, instead of only every 50 cycles. Thanks to @davidepatti for finding it.
  (PR #1978)
- Web UI text areas, scrollbars and borders now follow the theme selected in the
  app instead of the operating system's theme, which could make text invisible.
  (PR #1846)
- Web UI help dialog is full-size again. (PR #1852)
- Linux Electron app no longer shows `Cannot GET /` on startup, and the Chinese
  PDF manual is now attached to releases. (PR #1745)
- Snap package builds on the `core26` base again and passes the Snap Store
  review. (PRs #2114, #2117)

### Changed

- Web UI now shows the Stats, Pipeline and Registers panels expanded by default
  on a first visit, so the simulator's core views are visible immediately.
  Returning users keep their last layout preference. (@Copilot, Issue #1697)
- Web UI visual refresh: centralized theme, new light and dark palettes, Inter
  typeface. Program actions (clear, open, save, restore sample) are grouped in
  a Program ▾ menu, and run controls appear contextually. (PRs #1903, #1835,
  #1836)
- Web UI rewritten in TypeScript and built with Vite, with a much smaller
  Monaco editor bundle and a larger unit-test suite. (PRs #1919, #1921, #1923,
  #1927, #1848, #1929)

## 1.4.0 (03/05/2026) - WalkOfLife

### Added

- Electron desktop application for Windows, macOS, and Linux, allowing the
  simulator to run offline without requiring a browser or internet connection.
  (@davidepatti)
- Embedded cache simulator as an alternative to external DineroIV, with
  configurable L1 data and instruction cache parameters (size, block size,
  associativity, miss penalty). (@davidepatti)
- `DMUL`, `DMOD`, and `DDIV` instructions with three-operand syntax (`rd, rs,
  rt`) from MIPS64 Release 6 ISA. The legacy two-operand `DDIV rs, rt` form
  remains supported. (Issue #867)
- Dark mode toggle in the desktop (Swing) UI with redesigned icons.
  (@smallg0at, Issue #796)
- CLI: SYSCALL 5 support for printf-like output. (Issue #1178)
- CLI: quiet mode is now the default, preventing simulator messages from mixing
  with program output; use `--verbose` to restore the previous behaviour.
  (Issue #1181)
- CLI: stylised ANSI-art banner (also shown when launching the Swing UI from a
  terminal), a colorised prompt that surfaces the CPU status, friendlier error
  messages, and a new in-shell `help` / `help topics` / `help <topic>` browser
  that pages through user-manual chapters bundled in the JAR. The banner can be
  suppressed with `--no-banner`. (PR #1737)
- "Reset to defaults" button in the Settings dialog of the desktop (Swing) UI
  to restore all preferences to their default values. (Issue #803)
- Parser: hexadecimal (`0x...`) and binary (`0b...`) literals are now accepted
  consistently across the assembly language, in addition to decimal. (PR #1670)
- Parser: label arithmetic offsets (e.g. `LD R1, label+8(R0)`, `label-N`) on
  memory-access instructions. (PR #1673)
- Synchronous exceptions (division by zero, integer overflow, FP
  overflow/underflow/invalid-operation/divide-by-zero) now report the faulting
  instruction and the pipeline stage where the fault occurred. (PR #1671)
- End-to-end test coverage for every remaining MIPS64 instruction; CI now
  enforces that no supported instruction lacks a regression test. (PR #1660)
- Documentation: user manual is now split into UI-independent (core /
  architecture) and UI-specific (Swing / Web) chapters, so each flavour ships
  only the pages that apply to it. (PR #1688)

### Fixed

- Parser now supports multiple adjacent labels pointing to the same address,
  instead of reporting a misleading "label not found" error. (Issue #1341)
- Circular `#include` detection now correctly detects both direct and indirect
  include loops instead of crashing. (Issue #610)
- Parser now provides a proper error message when instructions have missing
  parameters instead of throwing an exception. (Issue #1048)
- Parser: more descriptive error messages in common failure cases. (PR #1662)
- CLI: loading a program that has parser warnings (e.g., deprecated
  instructions) no longer fails.
- Hexadecimal values in `.data` section are now properly validated according to
  the declared data type size (e.g., `.byte 0xff` now works correctly).
  (@davidepatti)
- Hexadecimal immediates now support the full 16-bit range in instructions.
  (@davidepatti)
- CPU forwarding: branches now correctly stall 1 cycle on an ALU→branch hazard
  and 2 cycles on an LD→branch hazard when forwarding is enabled. The
  EX→ID and MEM→ID forwarding paths, which do not exist in the MIPS pipeline,
  are no longer falsely modelled. (Issue #702)
- `MOVF.D` / `MOVT.D` no longer leak the destination register's write
  semaphore, which previously caused any later reader to stall forever with
  forwarding enabled. (PR #1660)
- Pipeline: stage setters now enforce a no-overwrite precondition, catching
  inconsistencies in instruction movement across the pipeline at simulation
  time instead of producing silently wrong results. (PR #1661)
- Core: R2's ABI alias is now correctly `v0` (it was previously `v1`,
  duplicating R3's alias). The fix is visible in the Swing register panel.
  (Issue #1693)
- Desktop UI: Cycles window now always shows the first instruction correctly.
  (Issue #875)
- Desktop UI: in-app help can now be loaded when the JAR path contains spaces
  (e.g. `C:\Users\foo\JAR (1)\edumips64-1.3.0.jar`). (PR #1689)
- Documentation: corrected a number of errors in the user help across English,
  Italian and Chinese (`O_TRUNC` value, `CVT.W.D` integer domain, `BC1T`
  narrative, `IEEE 753` → `754`, `LDC1` missing `ft`, byte layout, SYSCALL 4
  file-descriptor range, etc.); restored the deprecation / misnomer warnings
  that had been stripped, and added a note clarifying that the `U` suffix on
  ALU instructions does not mean "unsigned". (PR #1690)
- Documentation: fixed broken image references in the FPU chapter. (PR #1672)
- Documentation: fixed typo in `LWU` instruction description. (@AptInit)

### Changed

- Removed leftover Italian text (comments, identifiers, example assembly
  programs) from the Java source code and `contrib/examples/`. (PR #1666)
- Code-quality cleanups in the Swing UI: intentional reference-identity
  comparisons are now explicitly annotated, and static-mutable fields are
  scoped to instances or proper constants. As a side effect, building a second
  `GUITheme` no longer silently flips dark mode on the already-existing
  instance. (Issues #1715, #1716; PRs #1718, #1719)
- Build: updated to Gradle 9.5.0. (PR #1721)
- Updated various dependencies for security and compatibility improvements.

## 1.3.0 (16/10/2023) - Lourdes

### Added

- Simplified Chinese translation, both the in-application help and the HTML/PDF docs. (@smallg0at)
- `DMUHU` instruction.
- New, modern look & feel.
- Dev container for easier development.

## Fixed

- Documentation: fixed name of `SLTIU` (@galloj)
- Documentation: fixed `BGEZ`
- Documentation: fixed typo in dev docs (@winstonpurnomo)
- Lots of dependency updates :)

## Changed

- **BREAKING CHANGE**: `DMULU` is now correctly implemented according to MIPS64
  Release 6 ISA, and not using the old WinMIPS64 syntax. This will break older
  programs using the old syntax.
- Major update to web UI dependencies (@pviotti)

## 1.2.10 (05/03/2022) - FP - Freedom and Peace

### Added

- New Snapcraft packages for armhf (e.g. Raspberry PI) and other architectures

### Fixed

- Parser incorrectly interprets hexadecimal immediates (Issue #450)
- Some floating-point division cycles missing in Cycles window (Issue #646)
- Infinite RAW stall in floating-point code (Issue #304) (yes, *again*)

### Changed

- Migrated to JDK (and JRE) 17

## 1.2.9 (08/11/2020) - Baby Shark

### Added

- Unit tests for multiple instructions (PR 488)

### Fixed

- LUI modifies static field of `ALU_IType` breaking the simulator every time it is run (Issue #501)
- Character encoding issues in manual (Issue #489)

## 1.2.8 (22/10/2020) - NLMS

### Added

- New experimental command-line interface, started with the --headless command-line option
- Windows installer (MSI)

### Changed

- EduMIPS64 now uses Java 11, to benefit from modern Java features
- Adopted picocli for command-line options
- Removed the JAR with no bundled dependencies, since start-up now depends on picocli

### Fixed

- Factor out the argv parsing logic (Issue #199)
- LUI instruction throws IndexOutOfBoundsException (Issue #475)
- Missing help in JAR (Issue #476)
- Fix italian flag icon (Issue #420)
- Code quality improvements

## 1.2.7.1 (13/04/2020) - Hope

### Fixed

- div.d incorrectly emits SEVERE logging statement (Issue #315)
- Issues with v1.2.7 packages (Issue #311)

## 1.2.7 (11/04/2020) - Hope

### Fixed

- RAW stall in combination with FPU caused instructions to disappear (Issue #304)
- Some instructions not showing correctly in Cycles UI (Issue #304)

### Changed

- Using GitHub Actions instead of Azure Pipelines as CI.
- Added timeouts to tests

## 1.2.6 (26/01/2020) - Phlegmatic

### Added

- Alias DMULU for DMULTU (Issue #249)

### Fixed

- Trying to store a large memory location in an immediate field causes EduMIPS64 to crash (Issue #255)
- Fixed NullReference in the CLI application (#258)

### Changed

- Improved the way OOM errors are handled (Issues #257 and #266)
- Increased default data memory to 640 kB (Issue #268)
- Improved the bug report dialog (Issue #262)
- Code quality improvements (Issue #222, still open)
- Migrated back to Gradle from Bazel (Issue #226)

## 1.2.5 (31/08/2018) - Eden

### Added

- Show CPU state in the main window (Issue #78)

### Fixed

- Cycles display is wrong for code shown in attachment (Issue #48)
- Changing the forwarding setting should reset the simulator (Issue #98)
- It should be impossible to both mask synchronous exceptions and terminate on synchronous exceptions (Issue #111)
- Fix cycles UI for hailstoneenglish.s (Issue #134)
- Add building PDFs to Travis (Issue #168)
- While parsing LW and SW instructions, offset cannot be negative or above 8192 (Issue #175)
- Migrate to Bazel (Issue #180)
- Splash screen not working (Issue #195)

## 1.2.4 (17/12/2017) - Nicolosi

### Added

- Ability to set font size.
- Show both register numbers and MIPS32 aliases (Issue #67)
- Performance improvements (stop using exceptions for RAW stalls, improve use
  of Swing threading).

### Fixed

- Proper use of Swing and threading (Issue #11)
- Run CycleBuilder inside the CPU (Issue #147)
- In some cases, the simulator fails to add the WB state to the Cycles
  window (Issue #148)
- EduMIPS64 is unusable on 4k displays (Issue #159)
- Poor UI behavior with dual monitors (Issue #162)
- Improved modularity by removing unnecessary cross-module dependencies.

## 1.2.3 (04/05/2017) - Angelo

### Added

- Compiled the core to JavaScript. It's possible to run the EduMIPS64 core
  in the browser! A very simplistic prototype is available at
  <www.edumips.org/edumips64.html>.
- Developer guide, with documentation useful for developers that want to
  contribute.

### Fixed

- Values that exceed data types' limits are silently discarded in .data (Issue
  #1)
- Parsing an invalid double should raise IrregularStringOfBitsException (Issue
  #77)
- Lots of code quality fixes, thanks to the Codacity analysis
- Added more unit tests (including, but not limited to, FPU, SYSCALL and
  out-of-order execution. Started tracking and improving code coverage
- Fixed a flaky unit test (#125)
- Added typed configuration keys (#130)
- Removed all uses of the Singleton design pattern (Issue #83)
- CRLF bug on windows (Issue #95)
- The code size should not take into account BUBBLE instructions (Issue #84)
- Better dependency handling (Issue #74)
- Fixed handling of the %% placeholder in the parser
- Fix no-GUI execution (#133) - the GUI is correctly not updated if the "sync"
  option is disabled.
- Fix CycleBuilder bug when the same instruction is in the pipeline multiple
  times (#139)
- Sped up CycleBuilder logic a lot, addressing the non-UI root cause of #132

## 1.2.2 (10/06/2016) - Contrada Fumata

### Fixed

- JR does not respect RAW stalls (Issue #68)

## 1.2.1 (21/05/2016) - IFSC

### Fixed

- Ghost instruction fetched at the end of program (Issue #50)
- Problem with syscall 0 after branch (Issue #51)
- Movn and movz problem after branches (Issue #63)
- Limited number of labels (Issue #64)
- Several issues related to code quality (Issues #41, #42, plus several other
  small problems not listed in the issue tracker)

## 1.2 (01/06/2013) - Ringsend

### Added

- Build JAR for every master push and make it available at a known location
  (Issue #30)

### Fixed

- Settings window's buttons are often hidden (Issue #38)
- StringIndexOutOfBoundsException raised at run-time (Issue #36)
- The Dinero frontend sometimes hangs while running Dinero under Windows
  (Issue #35)
- Consistency issues between the Settings window and the actual options' value
  (Issue #34)
- Missing Italian strings for --help (Issue #33)
- Splash screen not working for "slim" jar (Issue #31)
- Dinero Frontend does not support paths containing spaces for the DineroIV
  executable (Issue #29)
- Dinero tracefile tracks both Load and Store memory accesses as read (Issue
  #28)
- Refactor sphinx conf.py code internal-cleanup (Issue #18)
- Automatically populate version fields throughout the code/docs (Issue #17)

## 1.1 (16/03/2013) - Charleroi

### Added

- New configuration preference storage system: cross-platform and based on a
  standard Java feature (Issue #27) (andrea).
- New Ant targets to build JAR files with no embedded libraries, useful for
  distro packagers (andrea)

### Fixed

- Issue #9 (Handle the JavaHelp dependency in a better way) (andrea)
- Issue #13 (Fix src-release ant target) (andrea)
- Issue #20 (Forwarding error with a H&P example) (andrea)
- Issue #21 (Add contact information in the first page of the help) (andrea)
- Issue #24 (Mention github issues link in the bugs report dialog) (andrea)
- Issue #25 (Resource mechanism doesn't work when the app is not inside a JAR
  file) (andrea)
- GUICycles window was not behaving correctly when the same instruction was
  present multiple times in the pipeline. (andrea)
- General code clean-up:
  - added several unit tests, including some for the forwarding feature;
  - source code moved to the org.edumips64 package;
  - better source code organization, with directories that match the package
    hierarchy;
  - fixed the style, by using an external linter;
  - enabled compilation warnings and fixed all of them;
  - refactored the GUICycle code;
  - converted everything that needed conversion to UTF-8.

## 1.0 (24/11/2012) - Philadelphia

### Added

- Floating Point Unit support (developed by max83t)

### Fixed

- Issue #14 (ant javadoc not working)
- Issue #15 (Make debug mode change verbosity)

## 0.5.4 (28/02/2012)

### Fixed

- Issue #2 (Misaligned memory operations are not handled correctly)
- Issue #10 (Random freeze when executing SYSCALL 5 under Java 7)
- added unit testing code; added some unit tests
- added regression tests for issues #2 and #7.

## 0.5.3 (19/09/2011)

### Added

- Embedded JavaHelp viewer (andrea)
- Converted the TeX docs to RST, so that the same sources can be used for
  the PDF manual and for the newly-embedded JavaHelp viewer (andrea)
- Added Splash Screen (visible with Java6+, not shown with Java5) (andrea,
  vanni)
- Added labels to the GUIData frame; fixed GUIData and GUICode default column
  widths so that they can be read (andrea)

### Fixed

- bugs #8 (Weird GUI under Mac OS X) and #9 (Incorrect behavior of
  MOVN and MOVZ)
- Added GUIData/GUICode column labels update on language change (andrea)
- Fixed a bug that disallowed access to odd memory locations from the code
  (odd labels were not correctly parsed).
- Changed logging mechanism to use java.util.logging (andrea)
- Removed GUI Log viewer, the debug messages now go to stdout (andrea)

## 0.5.2 (17/04/2008)

### Fixed

- stall for synchronous exceptions and forwarding (max83t)
- Java 6 Swing bug (andrea)
- ReportDialog bug (mancausoft)
- aligned read/write with labels (andrea)
- MIPS32 alias visualization (thegoodgiant)

## 0.5.1 (24/08/2007)

### Added

- Updated embedded manual with a SYSCALL page (jesky)
- Added the MIPS alias to each register's name in the Registers window (andrea)
- Added debug info to svnjar (mancausoft)

### Fixed

- Parser bug fixes (mancausoft)
- Memory bug fixes (mancausoft)
- Fixed MOVN/MOVZ behavior (andrea)
- Manual fixes (jesky)
- Fixed Jump-after-Break bug (andrea)
- Fixed OSX issues (mancausoft)

## 0.5 (05/06/2007)

### Added

- Implemented a subset of MIPS32 instructions:
  - ADD, ADDI, ADDIU, ADDU
  - DIV, DIVU
  - MULT, MULTU
  - SLL, SLLV, SRA, SRAV, SRL, SRLV
  - SUB, SUBU
- Added LO and HI registers visualization in GUI (max83t)
- More graceful error window for erroneous memory access (andrea)
- Bug fixes for SYSCALL 1 and 5 (andrea)
- Updated manual (MIPS32 group, andrea)
- Clear button for the I/O window (andrea)
- Changed default interval between cycles from 100ms to 10ms (andrea)

### Fixed

- Fixed compilation under Java 6 (andrea)
- Bug fix in the locale files (andrea)
- Bug fixes for the parser (max83t, mancausoft)
- Bug fixes for the Error Dialog (mancausoft)
- Bug fix for negative labels in load/store instructions (mancausoft)
- DSRAV fix (MIPS32 group)

## 0.4.2 (22/04/2007)

### Added

- Added DADDIU instruction, and marked DADDUI as deprecated (mancausoft)
- New instructions: B, BGEZ, DMULTU, DDIVU (mancausoft)
- Standard MIPS aliases for the first 32 registers (thegoodgiant, jesky,
  lorenzo)
- Updated all the manuals (andrea)

### Changed

- Changed the default Dinero Tracefile output filename (andrea)

### Fixed

- Fixed a parsing bug with big values (mancausoft)
- Fixed a bug regarding SynchronousException (mancausoft)
- Bug fixes for the manuals (andrea)
- Solved a bug that happened opening files (andrea)
- Fixed DMULT in order to use HI and LO registers (mancausoft)
- Solved a bug in the CPUGUIThread class that made the graphics not synced
  with the CPU status at the end of the execution (andrea)
- Fixed the availability of some menus during the execution (andrea)
- Fixed a bug that didn't allow the Dinero Tracefile to be written (andrea)

## 0.4.1 (31/03/2007)

### Fixed

- Corrected a bug in the LUI instruction (mancausoft)
- Corrected a bug in the manual regarding the LUI instruction (andrea)

## 0.4 (18/03/2007)

### Added

- New PDF manual (andrea)
- Italian translation of the PDF manual (simona)
- #include command (mancausoft)
- .word64 directive (andrea)

### Fixed

- Fixed a bug in SYSCALL 5. (andrea)

## 0.3.6 (10/10/2006)

### Added

- Added the ability to mask synchronous exceptions and to make those
  exceptions stop the CPU (andrea)
- Appended three dots to those menu items that open new dialogs, according
  to a widespread convention (andrea)

### Changed

- Removed an useless debug print in the BREAK instruction (andrea)
- Changed the "Run to" text to "Run", the "Completa" text to "Esegui". and
  the "Esegui" menu text to "Esecuzione (andrea)

## 0.3.5.2 (17/09/2006)

### Fixed

- Fixed applet behaviour. (andrea)
- Fixed Parser recognizing of TRAP 0 and SYSCALL 0 (andrea)

## 0.3.5.1 (17/09/2006)

### Added

- TRAP 0 is recognized as the end of the program, like SYSCALL 0 and HALT (andrea)

### Fixed

- Fixed a bug in labels handling: now only case insensitive labels are
  accepted (andrea)
- Fixed a bug in BitSet64 regarding bit alignment in unsigned bytes writing (andrea)

## 0.3.5 (17/09/2006)

### Fixed

- Fixed the Memory and SymbolTable interfaces. Now all memory accesses via
  labels are done through the SymbolTable, and memory accesses via address
  are done through Memory.
  This object contains instructions and memory elements.
  I've removed all the old get() and set() methods that accepted an index in
  SymbolTable and MemoryElement. Now every access must be done using the
  address as a parameter. (andrea)
- Fixed the "package" ant task, that builds automagically a .jar and a
  .tar.bz2 file from the edumips64 directory (andrea)

## 0.3.4 (17/09/2006)

### Added

- command line options (andrea):
  -h (--help)         shows a little help
  -f (--file) filename    opens a new file
  -d (--debug)         enters debug mode
- SYSCALL 1, 2, 3, 4 implemented!
  They are the EduMIPS64 equivalent of the open(), close(), read() and write()
  POSIX syscalls. More documentation will follow (andrea).
- Makefile updated with the I/O icon (mancausoft)
- The parser now recognizes SYSCALL 0 as HALT, and it doesn't complain if a
  SYSCALL 0 closes the program (mancausoft)

### Changed

- The HALT instruction is added to the list of deprecated instruction (mancausoft)

## 0.3.3 (09/09/2006)

### Added

- The SYSCALL instruction is born! Right now only SYSCALL 0 and 5 work:
  . SYSCALL 0: acts exactly like the HALT instruction. [exit()]
  . SYSCALL 5: roughly acts like printf(), supporting only the following
  placeholders: %s (string), %d (integer), %i (same as %d), %% (literal %)
  SYSCALL works like WinDLX's SYSCALL: it expects in R14 the address of its
  parameters and places the return value in R1. SYSCALL 0 doesn't return
  anything, but SYSCALL 5 returns the number of bytes written to STDOUT.
  SYSCALL 5 is Dinero-friendly: it records every memory access it does in
  the tracefile. More documentation will follow. (andrea)
- New TRAP instruction, alias of SYSCALL, added for the sake of
  compatibility with WinDLX. (andrea)
- .ascii and .asciiz parser directives, used to save strings in memory.
  .ascii saves it in memory "as is", while .asciiz automatically adds a null
  byte at the end of the string. The backslash character is used to escape
  special characters (\n, \t, \0, \"). Here's the syntax:
  .ascii "string1"[, "string2"[, "stringN"]]
- Added the BREAK instruction, that stops the execution as soon as it enters
  in the ID stage. (andrea)
- Basic I/O window, that automagically pops up when something is written to STDOUT (andrea)
- Made the Settings menu item gray when the CPU is running a program, to
  prevent race conditions on the configuration settings (andrea).
- Added the version number to the statusbar welcome message (andrea)
- Added the right locale entries for the log window's title. (andrea)
- The .space instruction now accepts an hexadecimal parameter too. (andrea)
- Parser code improvements and cleanups (mancausoft + andrea)

### Fixed

- Corrected a bug that made fatal errors send the CPU in an infinite loop.
  At least, now we can read the log when there's a fatal error. (andrea)
- Solved a little bug that caused the cycles number not to reset correctly (andrea)

## 0.3.2 (08/09/2006)

### Added

- New .space directive, that allows to reserve some space in memory. It
  takes as a parameter an integer indicating the number of bytes to reserve. (andrea)
- Added a log window, that tracks the execution of EduMIPS64. Messages can
  be printed via the ui.GUILog methods, called on the static Main.logger
  object (andrea)
- Ant buildfile added. On my PC, make achieved a 22 seconds build time,
  while Ant achieved a 4 seconds build time, due to its ability to consider
  dependencies. Some targets are not ready, but jarfile is built by simply
  executing "ant". (andrea)
- Advanced frames handling (improved tiling algorithm, ability to hide/unhide
  windows from menu) (andrea)

### Changed

- The "Execute" and the "Tools" menu now become gray if all the inner items
  are not available (andrea)
- Log window icon (vanni)
- CPUGUIThread now doesn't wait for the sleep interval to pass when a single
  step is issued (andrea)

### Fixed

- Integer overflow and division by zero exception handling.
  The execution is stopped if one of these exceptions is raised. This solved
  a previously unknown bug: after an integer overflow, EduMIPS64 entered in
  an infinite loop. Now it works (andrea)
- Removed a debug print in CPUGUIThread (andrea)
- Added Vanni in the Main class copyrights, because a significant portion of
  that class' code is written by him (andrea)

## 0.3.1 (03/09/2006)

### Added

- Added the ability to customize the delay between cycles in verbose mode (andrea)
- The jar file can be used as an applet (vanni)

### Fixed

- JDialog + XGl fix (mancausoft + andrea)
- JApplet + XGl fix (mancausoft)

## 0.3 (23/07/2006)

### Added

- Added a progress bar that warns the user that the CPU is executing
  something (andrea)
- Added an option that allows the user to choose if he wants to see the
  progress of the multi-step execution via GUI or not. (andrea)
  - Handled the FileNotFoundException exception in the Main class. (andrea)
- In DineroFrontend, dineroIV is invoked if you press Enter when you are in
  the parameters textfield. (andrea)

### Changed

- Updated the manual according to the last changes. (andrea)

## 0.2.9 (22/07/2006)

### Added

- Created a thread that controls the CPU and the GUI. (antonella e andrea)
- Stop menu item, used to stop the execution at any time. (antonella e
  andrea)
- Minor changes to the GUI code in order to support multi-threading. (andrea)
- Internal code fixes: implemented a real state machine for the CPU and the
  GUI menu items that are enabled/disabled. For info about the four states,
  see the CPU.java documentation and source code. (andrea)
- Minor documentation and code improvements (andrea)

## 0.2.2 (06/07/2006)

### Changed

- Improved error and crash window (vanni)

## 0.2.1 (29/06/2006)

### Added

- Added the Dinero Path to the Preferences (vanni)
- The parser reads the file as it's ISO-8859-1. (mancausoft) [Will be made customizable later].
- Added some instructions in the Italian manual (Vanni)

### Changed

- Better About Window (vanni)

### Fixed

- Fixed the "negative memory address" bug (mancausoft)
- Fixed a bug in the CPU reset: now LO and HI are correctly resetted (andrea)

## 0.2 (26/06/2006) [Public Release]

### Added

- Now in the titlebar there's the version number (andrea)

### Fixed

- Fixed Dinero Frontend font that in some PCs wasn't monospaced. (andrea)
- Fixed a DDIV bug: semaphores where wrongly decremented if there was a
  division by zero and forwarding was disabled (mancausoft)
- Fixed a micro-bug in the translations (andrea)

### Changed

- Changed DineroIV default options (andrea)

## 0.1.5 (25/06/2006)

### Added

- The status bar displays the decimal value of a register or of a memory
  cell if you click on it (vanni) [I told you that the status bar would be useful.. :P]

### Changed

- Updated the manual in order to include recent features. (andrea)

### Fixed

- Removed accented letters from the italian version of the manual (ale)
- Now the Manual is a modal dialog, so we solve the multiple-opening
  manual bug (andrea)
- Solved the "impossible focus" bug for each dialog. (andrea)
- Fixed a little bug that made possible to select Dinero Frontend or Write
  dinero tracefile if you opened a file after you completed the execution of
  another file (andrea)
- Fixed the "row selection" bug in the Registers frame: now you can interact
  only with GPR registers, as FP registers don't exist. (vanni)

## 0.1.4.1 (25/06/2006)

### Fixed

- Fixed the missing translations bug (GUIManual && StatusBar) (andrea)
- Fixed a bug that didn't make forwarding enabled from the GUI Config (andrea)

## 0.1.4 (25/06/2006)

### Added

- Added a status bar, that will be useful later. (andrea)
- Replaced all the Configure menu items with a configuration dialog (Vanni)
- Internationalization of the Manual window, plus adding version info from
  the Main class (andrea)
- The code window now focuses on the IF row even if it's not in the range
  of currently visible rows (andrea)

### Fixed

- Fixed the "Timmy bug": memory location that don't hold a value ara
  automatically set to zero and a warning is shown (mancausoft)
- Fixed a bug that crashed the parser if after a comma there
  wasn't a parameter for the instruction (mancausoft)
- Recent files list isn't allowed to hold multiple copies of a file (andrea)
- Improved the look&feel of the Manual window (filippo)
- Fixed a bug in the instruction set: the DMULT instruction was called DMUL (massimo)
- Fixed a bug in the parser that made possible to open malformed asm files (mancausoft)
- Little bugfix: if the opened file contains syntax errors, the window
  title is correctly cleaned (andrea)

## 0.1.3 (23/06/2006)

### Added

- Updated documentation for the new warnings menu option (andrea).
- Added an option to enable/disable warnings (vanni).

### Fixed

- Fixed the bug in the Gui Code frame that made the fetched instruction
  not to have its own colored background (andrea).
- Fixed the DineroFrontend CPU Burst bug (massimo + mancausoft).
- Debug printouts cleanup (andrea + vanni)

## 0.1.2 (20/06/2006)

### Added

- Added the split size chooser in the Cycles window (Filippo)
- Added a note in the changelog with the name of the author of the change
  entry (andrea)

### Fixed

- Fixed (maybe) the GREAT FORWARDING BUG (mancausoft)
- Dinero Frontend now works under Windows and Linux, with the standard
  Dinero distribution. (mancausoft)
- Fixed a bug in the Statistics window: CPI's now are back (Ale)

## 0.1.1 (19/06/2006)

### Fixed

- Improved the cycles windows (vanni)
- The statistics windows is now fully internationalized (andrea)

## 0.1 (17/06/2006)

### Added

- Recent files list (vanni)

### Changed

- Dinero frontend disabled under windows (andrea)

### Fixed

- Fixed the "infinite open" bug (mancausoft)

## 0.0.8 (16/06/2006)

### Added

- Added release_notes, readme, changelog, install, authors to the source
    distribution (andrea)

### Fixed

- Fixed the config bug: saving config file into the .jar didn't work if
    there were spaces in the current directory name (andrea)
- Closing the manual Window doesn't exit the program anymore. (vanni)

## 0.0.7 (15/06/2006)

### Added

- First numbered release, contains almost all the planned edumips64
    features. (edumips64 team)
