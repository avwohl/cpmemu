# Changelog

All notable changes to **cpmemu** are documented here.

This file starts at `v4.7.0`; `v4.6.0` is the tag it measures from, not an
entry here. For most of this project's life the record of a
change has been the commit message that made it, and those messages are longer
and more specific than any changelog entry — they carry the measurements, the
counter-examples and the things that were deliberately *not* done. This file
summarises and points; `git log` is the detail. Open work is in
[`todo.txt`](todo.txt).

## [Unreleased]

**NOTICE names Mike Douglas and gives the correct tnylpo path.** The DFSG
team's automated review of the Debian upload 4.16.1-1 found that
`debian/copyright` did not name Mike Douglas. His May 2013 change note is in
the headers of `tests/8080/8080exm.mac` and `8080exm.prn`, and NOTICE did not
name him either. NOTICE also said that the tnylpo code came from `src/cpu.c`.
tnylpo has `cpu.c` at the top of its repository. NOTICE now also says that
`tests/8080/README.md` is part of cpmemu and is not one of the copied files.
The review found that the `tests/8080/*` stanza of `debian/copyright` gave
that README to Cringle and Bartholomew under GPL-2+. The `debian/copyright`
fixes for the README, for Mike Douglas and for the tnylpo path are on
`debian/latest` (commit 3eac046), and need no new upstream release.

**`docs/debian-upload.md` gives the steps for a fixed upload of the same
version.** While NEW has a version, mentors.debian.net deletes each upload of
the package at that version or a lower one, every 10 minutes. So the upload
in NEW must be rejected, and ftp-master's `new.822` must no longer list
cpmemu, before the workflow uploads the fix. The sponsor asked that the
changelog keep its one entry with only a new date, and that the re-upload
change only `debian/copyright`. The RFS bug, not the changelog, says what
changed.

## [4.16.1] - 2026-11-28

**A workflow builds, signs and uploads the Debian source package.**
`.github/workflows/debian-upload.yml` starts only by hand. Its `build` job
builds the tip of `debian/latest` in `debian:sid` from the GitHub tarball of
the upstream tag, then runs the test suite, lintian and the autopkgtest. Its
`sign` job, on a fresh runner that runs no code from the package, signs the
source package with the key in the secret `XDEB_GPG_PRIVATE_KEY` and verifies
the signatures. Only when the `upload` input is set does the workflow upload
the package to mentors.debian.net. `docs/debian-upload.md` gives the steps and
the secrets.

**The pty console tests no longer fail in a pbuilder chroot.** The Debian
review of RFS bug #1155325 reported two failures in pbuilder: "the terminal is
put back on a quit" and "... on an interrupt", each with "it never finished".
pbuilder starts the build with `&` from a shell with no job control, so the
build starts with SIGINT and SIGQUIT ignored. By design, the emulator does not
change a signal that it inherits with the ignore action, and
`tests/pty_console.cc` gave its ignored signals to the emulator.

Now each child of the harness sets the default action for each signal that the
cases send. It also unblocks all signals before it starts the emulator. Two new
cases examine the design: an emulator that starts with SIGINT or SIGHUP ignored
must not stop on that signal.

**`tests/run_tests.sh --emu=PATH` tests an installed emulator.** The suite
then does not build the emulator, and it does not write into the source tree:
the 8080 unit tests build in a copy of `src/`. The Debian autopkgtest uses it
on `/usr/bin/cpmemu`.

The copies for the unit tests and the Windows cross-compile are now made
writable, so a read-only source tree works. `--help` now prints the whole
comment at the top of the script. Before, it printed lines 2 to 45.

**`--zex` prints each instruction group when the group completes, and
`CPMEMU_ZEX_JOBS=N` runs up to N of the three exercisers at the same time.**
Before, the suite printed no line between the start and the end of an
exerciser. A Debian buildd stops a build after 150 minutes with no output.
The default is one at a time, as before.

The suite now applies the cap of `CPMEMU_ZEX_TIMEOUT` itself, without
timeout(1). Thus a ^C or a kill of the suite also stops the exercisers. GNU
timeout puts itself in a process group of its own, so these signals did not
reach an exerciser that ran under it. The Debian package (branch
`debian/latest`) runs `--zex` in its build, with the `parallel=N` of
`DEB_BUILD_OPTIONS`.

## [4.16.0] - 2026-11-24

**`NOTICE` credits the tnylpo code in the CPU core.** Two parts of the CPU core
come from `cpu.c` of tnylpo, by Georg Brein, under the BSD 3-Clause license:
the DAA instruction in `src/qkz80.cc`, and four helpers in
`src/qkz80_reg_set.cc` (`add8_bitwise`, `sub8_bitwise`, `add16_bitwise`,
`sub16_bitwise`). The code carried only the comment "based on tnylpo". The BSD
license requires the copyright notice and the license text in each copy of the
source and in the documentation of each binary copy. The new file `NOTICE` has
the license text, and the comments in the two files name the origin and point
to `NOTICE`. `NOTICE` also names three old notes in `docs/archive` that quote
parts of that code.

The `.deb` and the `.rpm` now include `NOTICE` beside `LICENSE`. The macOS
archive and the Windows MSIX now include both files. Before, neither of these
two packages had a license file.

**cpmemu is under the GPL version 3 or later, and `LICENSE` says only the
license.** `LICENSE` had the GPL-3 text with its appendix filled in under the
title of another project, and the appendix said "version 3 or any later
version". A second notice under it said "version 3" only.

`LICENSE` is now the GPL-3 text exactly as the FSF publishes it. `NOTICE` and
the README give the copyright, Copyright (C) 2025-2026 Aaron Wohl, and the
license, GPL version 3 or later. The `.deb` and
the `.rpm` give the license as `GPL-3.0-or-later`. Before, they gave `GPL-3.0`.

**The Z80 exercisers have their source, and eight test files without source are
gone.** `tests/zexdoc.com` and `tests/zexall.com` are Frank D. Cringle's
exerciser, under the GPL version 2 or later, and the tree did not hold their
source. `tests/zexdoc.mac` and `tests/zexall.mac` now hold the source, from
agn453/ZEXALL, and the two `.com` files are byte-identical to the builds in
that repository.

The tree no longer has eight small files (6 to 81 bytes) with no source:
`tests/test1.com`, `test_aluop_compare.com`, `test_ccf.com`, `test_cpl.com`,
`test_daa1.com`, `test_daa_cpl_scf_ccf.com`, `test_ld16.com` and
`test_scf.com`. No check, document or CI job used them. Debian requires source
for each file in a source package. `tests/8080/8080exer.png` is gone as well: a
screenshot of exerciser results, copied with the 8080 exercisers from
superzazu/8080, that names no author and that nothing used.

**The makefile adds to `CXXFLAGS`, `CPPFLAGS` and `LDFLAGS`.** `src/makefile`
set `CXXFLAGS` with `=`, so a `CXXFLAGS` from the environment had no effect.
`CPPFLAGS` was not used, and `LDFLAGS` was on the `cpmemu` link line only.
`make CXXFLAGS=-O0` also removed `-std=c++11` and `-I.`, and the build failed.
Now the makefile adds its own flags to the flags of the caller, on every
compile and link line. `-O2` is the default when the caller gives no
`CXXFLAGS`.

Measured in a Debian unstable container with the flags from `dpkg-buildflags`:
the build gives no warnings. `hardening-check` finds a position-independent
executable, the stack protector, fortified functions, read-only relocations and
branch protection. The suite passes there with 0 failed; the checks that need
um80, which is not in Debian, skip.

**`--version`, and one place for the version.** `cpmemu --version` prints
`cpmemu`, the version, the copyright and the license on stdout and exits with
status 0. The version is now
written only in `src/version.h`. `src/makefile` and `src/CMakeLists.txt` read
the version from that file. Before, the two build files each held a copy, and
the program held none.

**Man pages.** `man/cpmemu.1` and `man/cpm_disk.1` are new, and both give the
copyright and the license. `make install`, the CMake install (and so the macOS
archive), the `.deb` and the `.rpm` install them. A new check fails if
`man/cpmemu.1` has no entry for an option that cpmemu accepts. `docs/usage.md`
also gets the `--gdb-listen` row that it did not have.

`tests/run_tests.sh` has two new checks, and the suite goes from 371 to 373
checks.

## [4.15.0] - 2026-11-24

**`--help` prints the option list.** Before, cpmemu took `--help` for the name
of a program and stopped with `Cannot open --help`. Only a run with no
arguments printed the list, on stderr, with exit status 1. Now `--help` prints
the list on stdout and exits with status 0. `--help` can come before or after
the program name, and the program does not run. Thus a CP/M program run as
`cpmemu prog.com --help` no longer gets `--help` in its command tail.

A run with no arguments prints the same list on stderr, with exit status 1, as
before. A run with options and no program now gives the hint
`Run 'cpmemu --help' for the options.` `tests/run_tests.sh` has four new checks,
and the suite goes from 367 to 371 checks.

## [4.14.0] - 2026-11-24

**A ^C check finds no key once redirected input has ended (issue #5).** When
stdin was a file, `/dev/null` or a pipe that had ended, every console status
call answered "a key is ready". A program that looks for ^C between pieces of
work then read past the end of input at each check. The 1024-read stop ended
the program part way, with exit status 0.

A HI-TECH C compile stopped in the link and left a broken `.COM`. A program
that HI-TECH C builds stopped after 1023 records. An MBASIC `FOR` loop stopped
before it printed, and a `PRINT` loop stopped at 511 of 3000 numbers.

Now the status calls (BDOS 11, BDOS 6 with E = FEh or FFh, BIOS CONST) answer
"no key" once input has ended, as a terminal that nobody types on does.

Two rules still tell a program that waits for a key that input has ended. In the
first, the registers come back to the same values about 64 times, at most 8
status calls apart. The memory stays the same, and the program reads and writes
no file. Such a program is in a loop that only a key can end, and every status
call answers it "a key is ready". In the second, every 16384th status call
answers "a key is ready" until the program reads the console. That rule reaches
an `INKEY$` loop that counts.

The blocking reads answer as before. `eof_idle = false` or `--no-eof-idle`
gives the earlier behavior. The look-ahead that finds the end of input is in
`cpmemu.cc`, and the platform layers did not change.

Measured on macOS with stdin from `/dev/null`, an empty file and an ended pipe:

- The HI-TECH C 3.09-21 compile of a sieve gives a `sieve.com` byte-identical
  to the build on a terminal.
- A HI-TECH C program writes and reads all 2000 records.
- Thirteen MBASIC programs that loop or print now print all their output.
  Four MBASIC `INKEY$` waits give the same output as before, in the same time.
- A review wrote guests to break the rules. Of 26 guests that wait for a key
  or read their input, 24 end with the same output as before. Two that print
  at each status call print more before the end. Three BDOS 6 pollers whose
  memory changes take 2 to 9 seconds to get to the 1024-read stop.
- Three guests that check for ^C with little work between the checks now run
  to their end.
- The tests of 80mcp, ucow and uplm80 give the same results as with 4.13.1. The
  uc80 tests pass: 4438 passed, 2 skipped.

`tests/run_tests.sh` has 13 new checks and eight new guests.
`tests/pty_console.cc` has three new cases, and `tests/win_console.cc` has
their Windows twins. The suite goes from 351 to 367 checks.

**`examples/compiler.cfg` runs the HI-TECH C driver (issue #5).** The comment
in the config said that the `C.COM` driver does not run here. 4.13.0 made
that statement false. The config also could not work with the driver. The
driver looks for its passes, libraries and headers on the current drive, A:,
and A: was the empty build directory, so the driver stopped with
`Can't execute $EXEC`.

Now C: holds the whole compiler, and an `ENVIRON` mapping gives the driver
`HITECH=0:C:`. A `*.H` mapping finds a header of the program's own in the
source directory. With the 3.09-17 and 3.09-21 drivers, a sieve compiles and
prints `1027 primes`, and `-O`, `-LF` and two source files work. The HI-TECH C
example in `docs/file_handling_notes.md` had the same fault and has the same
two new lines.

The compile runs with stdin on the terminal, from a file, from `/dev/null` or
from a pipe, because of the change above.

**Docs: the config-file reference moves to `docs/config_file.md`.** The
reference was most of `examples/README.md`, 242 lines against the 150-line
limit for a README. The text moved word for word, and the links to the
reference point at the new file.

**Tests: the suite gives a program its input file on a host with no
`timeout` or `gtimeout`.** On such a host, `tests/run_tests.sh` starts the
program with `&`. Without job control, bash then gives the program `/dev/null`
as stdin, not the file of the check.

The CI macOS runner has neither tool. There, the check "a ^C before the end of
input reaches the ^C check" got `DONE` in place of `BREAK`: 366 passed, 1
failed. The program now gets the file. Measured on macOS with the fallback
forced: 366 passed and 1 failed before, 367 passed after.

## [4.13.1] - 2026-11-23

**The emulator's own lines end in CR LF on a raw terminal (issue #5).** On
Linux and macOS, raw mode clears `OPOST`, so that a guest's bare LF moves down
in the same column as CP/M expects. The emulator's own lines on stderr -
`Loaded N bytes`, `Unimplemented BDOS function N`, the exit line, the BDOS
traces, the GDB stub's lines - ended in a bare LF too, and on the same
terminal each one left the next line, or the shell prompt after the exit,
starting in the column where the message ended. Every one of them now goes
through `platform::diag()`, which sends `\r\n` while raw mode is on and stderr
is the terminal stdin is, and `\n` to a file or a pipe. Windows is unchanged:
its console adds the CR itself. The GDB stub writes through a new
`gdb::message_sink`, null by default, because romwbw_emu, ioscpm, z80cpmw and
cpmdroid compile `gdbstub.cc` with platform layers of their own.
`tests/pty_console.cc` has two new cases that put stderr on the pty, and the
first fails on 4.13.0 with the bytes of the issue.

## [4.13.0] - 2026-11-23

**BDOS calls answer in HL, with A = L and B = H, as CP/M 2.2 does (issue
#5).** The 2.2 BDOS clears its result word on entry and leaves through
`lhld aret! mov a,l! mov b,h`, so an 8-bit answer comes back in L as well as
A with H = B = 0, and a call with no answer returns 0 in all four. The
emulator set A alone for an 8-bit answer and HL alone for 24, 27, 29 and 31,
and left the other registers as the program had them. HI-TECH C 3.09 reads
HL: its `write()` took the program's own HL after BDOS 34 for a failed write,
so `$$EXEC.$$$` was written wrong and `$EXEC` stopped with `Fmt err`. B is
now 0 after an 8-bit answer, as on 2.2, so a program that keeps a count in B
across a call has to save it. `tests/test_djnz.asm` did not, looped for ever,
and is fixed and rebuilt with um80. `tests/bdos_regs.asm` checks twelve
calls. Function numbers 41 and up still answer FFh where 2.2 answers 0. A
new "Return registers" section in `docs/CPM_SUPPORT.md` lists that and the
three other answers that differ from 2.2: 13 and 14 without its FFh for a `$`
file, 6 with E = FEh giving the CP/M 3 status where 2.2 gives 0, and 35
giving 0 where 2.2 always leaves FFh.

**A jump to 0000h follows a redirected warm boot (issue #5).** Every jump to
0000h ended the run with `Program exit via JMP 0`. HI-TECH C's `$EXEC` stores
the address of its own loop at 0001h so that each compiler pass comes back to
it through `JP 0`, and the compile stopped when the first pass finished. The
trap now ends the run only while the JP at 0000h still leads to the WBOOT
trap; once a program has pointed 0001h or the WBOOT entry of the BIOS jump
table elsewhere, the JP runs, as on a real machine. `tests/warmboot.asm`
checks both. The trap stays, rather than every `JP 0` running into WBOOT,
because ucow, uplm80, uc80's test runners, 80mcp and mbasic's toolchain
comparison read its stderr line as a program that finished normally. With the
two changes, HI-TECH C 3.09-17 from davidly/cpm_compilers compiles `E.C` and
`SIEVE.C`, and both programs run.

**Docs: the debugger plan lists the releases.** A new "Releases" section in
`docs/debugger_plan.md` lists the ten releases that carry the debugger work,
with what each one carries and how it was checked, and gives cpmemu 4.12.0
and romwbw_emu 1.51 in full.

## [4.12.0] - 2026-11-05

**Docs: `docs/gdb_stub.md` names 4.12.0 for `--gdb-listen`.**

**The stub's rule stop is a plain `T05`, and `swbreak` follows `qSupported`.**
A rule break (`set_rule_break`, the `wait-program` rule of romwbw_emu and the
three GUI clients) stopped with `T05swbreak:;`. GDB set no breakpoint there,
so GDB continued past the stop with no message, and `monitor wait-program`
could not stop a GDB session. The rule's stop is now `STOP_RULE`, reply `T05`,
and GDB 18.1 on romwbw_emu reports `Program received signal SIGTRAP` at the
program's first line. A breakpoint the debugger set still replies
`T05swbreak:;`, but only to a client that said `swbreak+` in `qSupported`
(and to one that sent no `qSupported`); `T05` otherwise, as the RSP asks.
udb80 0.4.1 refuses a rule stop without `swbreak`, so use um80 0.4.2 or later.
`tests/gdb_stub_test.py` has `case_no_swbreak` (2 checks).

**Docs: the debugger plan records the GDB stub in ioscpm, z80cpmw and
cpmdroid.** `docs/debugger_plan.md` gains "Phase 9 results: ioscpm, z80cpmw
and cpmdroid" (what each built and ran on this Mac, what the reviews found,
what is not verified) and the `--gdb-listen` and SSH tunnel results; its
Platforms table is current. `docs/qkz80_library.md` names the three new
consumers of `gdbstub.cc` and their platform layers.

**`--gdb-listen=ADDR`: the GDB stub on a network address, off by default.**
`--gdb` listens on 127.0.0.1, and a debugger on a different machine needed
an SSH tunnel. `--gdb-listen=0.0.0.0` (or the IPv4 address of one interface)
puts the stub on the network, with a warning on stderr for any address
outside 127.0.0.0/8: the stub has no password, and the debugger can write
the memory of a guest that can write host files. The option needs `--gdb`,
and a bad address is exit 1. The platform layer gains
`net_listen(addr, port, bound)`, which `net_listen_local` now calls, and
`Stub::listen` an address form with `gdb::parse_listen_address`.
romwbw_emu's `gdb_platform.cc` added `net_listen` first (18df746).
`tests/gdb_stub_test.py` has a `case_listen` (16 checks), and GDB 18.1
connected to the LAN address of the Mac with `--gdb-listen=0.0.0.0`.

**Docs: debug from another machine through an SSH tunnel.** The stub listens
on 127.0.0.1 only, and `docs/gdb_stub.md` did not say how a debugger on a
different machine reaches it. The new section "Debug from another machine"
gives the `ssh -L` command and the reason the stub stays on loopback (no
password, and `M`/`X` packets write guest memory of a guest that can write
host files). Measured with the 4.11.0 release: a connection to the LAN
address was refused, and GDB 18.1 through `ssh -L` to the LAN address of
the same Mac stopped at a breakpoint with a 6-frame `bt`.

**Docs: `docs/gdb_stub.md` names 4.11.0 as the first release with `--gdb`.**
The "What you need" list said to build from source; the released 4.11.0
macOS binary ran the same udb80 and GDB 18.1 session (a 6-frame `bt` of a
uc80 `-g` program from a clean PyPI venv).

## [4.11.0] - 2026-11-05

**Docs: the README names `--gdb`, and `docs/gdb_stub.md` says what to install.**
A Features line links [docs/gdb_stub.md](docs/gdb_stub.md), which before was
only one entry near the end of the docs list. The new section "What you need"
names cpmemu from source (the stub came after v4.10.0), um80>=0.4.0 and
uc80>=0.8.0 from PyPI, and a GDB with the Z80 target, which udb80 does not
need. "Most packages do not build it" became: the Homebrew `gdb` formula
configures with `--enable-targets=all`, and a GDB 18.1 built with the
formula's options ran a uc80 `-g` program from a clean PyPI venv to a 6-frame
`bt`. The bottle itself was not installed.

**The GDB stub serves banked memory: three hooks on `gdb::Target`, for romwbw_emu.**
Phase 9 of [docs/debugger_plan.md](docs/debugger_plan.md). romwbw_emu now
compiles `src/gdbstub.cc` from this tree behind a target of its own (decision
9). The target interface gained `read_code()` (the shadow stack reads opcodes
through the CPU's mapping, not through a memory view), `break_applies()` (a
breakpoint can depend on the bank, and `Stub::set_rule_break()` adds an address
that stops only when the target says so), `monitor_command()` (a `monitor`
command other than `bt`), `StepEvents::poll` (a step in which the target waited
asks the stub to look for ^C now) and `Tracker::reset()`/`seed()`. Each has a
default that keeps cpmemu as it was: `tests/run_tests.sh` gives 329 passed, 0
failed, 6 skipped before and after, and the cpmemu loop is not touched. The
cost is one `empty()` test of a set per instruction in the loop that runs with
`--gdb` only. [docs/qkz80_library.md](docs/qkz80_library.md#the-gdb-stub-is-a-second-channel)
says who compiles the stub.

**`--gdb`: a GDB remote stub, a shadow call stack and `--backtrace`.**
Phase 1 of [docs/debugger_plan.md](docs/debugger_plan.md). `cpmemu --gdb prog.com`
listens on 127.0.0.1 (port 1234, or `--gdb=PORT`, or `--gdb=0` with
`--gdb-port-file=FILE`) and stops before 0100H until a debugger connects. The
stub is in the new `src/gdbstub.cc`, with the sockets in `src/os/*/platform.cc`
(POSIX and Winsock) and one small target interface, so qkz80 does not change.
It keeps breakpoints in a table and writes nothing into guest memory, steps over
a BDOS or BIOS trap in one step, stops a HLT that nothing can end, takes ^C
while the guest waits for a key, answers `Z2`-`Z4` watchpoints and
`QCatchSyscalls`, and reports every way out of the run with a `W` or `X`
packet. `monitor bt` and `--backtrace` read the shadow call stack (D7 of the
plan). [docs/gdb_stub.md](docs/gdb_stub.md) has the details. Measured: a loop of
9.0e8 instructions takes 9.9 s without the options on the old binary and 9.9 s
on the new one (three runs each), because the plain loop is unchanged and a
second loop serves the options; with `--backtrace` it takes 15.0 s. GDB 18.1
(z80) with the `dbg2elf_proto` ELF for `sumto.com`: `break sumto.c:14`,
`continue`, `step`, `next`, `print total`, `bt`, `watch total` and `continue`
to `exited normally` worked. Two plan details were wrong and are fixed in the
plan: GDB 18.1 wants pc as 16 bits (a 32-bit pc gave `Remote 'g' packet reply is
too long`), and `vCont?` must list `C`. GDB 18.1 refuses `catch syscall` on a
Z80. 83 checks in `tests/gdb_stub_test.py`, run from `tests/run_tests.sh`: 246
checks before, 329 after. The Windows half (Winsock) was not compiled on this
machine; CI compiles it.

**`--gdb` review fixes.** Input on stdin that is not a terminal (a pipe or a
file) is no longer read while cpmemu waits for GDB to connect: `cpmemu --gdb
prog.com < script.txt` lost the whole script before (measured: `q` piped
before the connection, the guest still waited for a key after `c`). Now the
guest gets `q`. New checks: that case, the shadow entry pop at a BDOS trap
return (D7 rule 3; the check fails when the pop is removed), and a BIOS disk
error that ends the run with `W01`, exit status 1 and a `--backtrace` chain
(83 checks in the file, 329 in the suite, 323 before). The plan's D7 rule 2
now says what the stub does; `docs/gdb_stub.md` says which exit paths no test
reaches, that a breakpoint at 0100H is not reported by the first `c`, and
that the Windows ^C latency is 10 ms.

**HLT ran on like a NOP.** qkz80 sets `halted_` at a HLT, and nothing in
cpmemu read it, so a program that waited for the timer with `EI` and `HLT` went
straight on. HLT now waits: with `--int-cycles` the clock goes to the next tick
and the interrupt routine runs, and with no interrupt that can come the run ends
with `HLT at XXXX with no interrupt to end it` and exit status 1, where the CPU
would hang. `tests/hlt.asm` printed 0 for its three HLTs and prints 3 now; two
checks in `tests/run_tests.sh`. qkz80 does not change.

**A plan for source debugging and backtrace.**
[docs/debugger_plan.md](docs/debugger_plan.md) covers the compilers, upeepz80,
um80 and ul80, cpmemu, the RomWBW clients and z80fpga. cpmemu's part is a GDB
remote stub on a TCP port, with a shadow call stack. Two measurements shaped
the plan: LINK-80 3.44 refuses each extension item kind but 35H, so debug
info goes in a sidecar file, and GDB has had a z80 target since GDB 11.1.
Phase 1, cpmemu's stub, is built: see the entry above.

**A delete with `?` in the name deleted nothing.** BDOS 19 looked the FCB's
name up as one file, so `TEST?.TXT` found no file of that name and answered
`FFh` with `TEST1.TXT` to `TEST3.TXT` still there. 2.2's DELETE erases every
entry a search with the same FCB finds, and BDOS 19 now takes the list BDOS 17
builds. Reported by Steve Kemp in
[#4](https://github.com/avwohl/cpmemu/issues/4), found by `DELETE.Z80` in his
[cpm-test](https://github.com/skx/cpm-test).

**BDOS 28 and 29 were stubs, so a read-only drive was neither recorded nor
enforced.** 28 now sets the current drive's bit, 29 reports the vector, 13
clears it and 37 clears the drives DE names. Make, delete, rename and the
write calls (21, 34, 40) on a read-only drive end the run with `Bdos Err On
X: R/O` and exit status 1, which is 2.2's `CHECK$WRITE` without the wait for a
key; they used to change the host directory. cpm-test's `RO1` passes. Its
`RO2` and the read-only part of `COMPLETE.COM` expect `FFh` back from those
calls, which 2.2 never returns, and stop at the first one, as they would on
2.2. See [Read-only drives](docs/CPM_SUPPORT.md#read-only-drives).

Four checks in `tests/run_tests.sh` (`drv_del.asm`, `drv_ro.asm`); three
fail on 4.10.0.

**skx/cpm-test is a git submodule at `tests/cpm-test`, and the suite runs it.**
Pinned at a98f514. Each `.COM` runs alone in a new temporary folder; nothing
else in the submodule runs. 25 checks: 23 programs pass, and `RO2.COM` and
`COMPLETE.COM` must stop at the read-only drive with exit 1, as 2.2 does.
`TICKER.COM` is skipped, because cpmemu raises no timer interrupt. Against
4.10.0, DELETE, RO1, RO2 and COMPLETE fail. A clone without `--recursive`
skips the group, and `--require` fails on that skip; CI checks the submodule
out. How to vet a move of the pin is in
[docs/test_suite.md](docs/test_suite.md#vet-a-cpm-test-update). The detail of `tests/README.md` moved to
`docs/test_suite.md`, which leaves that README at 29 lines.

**BDOS 2 and 9 expand a TAB.** The CP/M 2.2 BDOS console output functions
move to the next multiple of 8 columns for a TAB; the emulator dropped the
byte. BIOS CONOUT and BDOS 6 still send it raw.

## [4.10.0] - 2026-09-24

**BDOS 20 and 21 read and wrote wherever the host stream had got to, not the
record the FCB names.** A CP/M file has no position of its own: a sequential
call reads or writes record CR of logical extent EX of module S2 - the record
BDOS 36 reports for the same FCB - and a guest may change any of the three
between two calls. cpmemu kept its own position in the host `FILE*` and only
counted CR up. DRI's MP/M II GENSYS opens `SYSTEM.DAT`, reads its two
records, sets CR back to 0 and writes the page it has generated; the write
appended, so `SYSTEM.DAT` grew by 256 bytes a run and the next run read the
stale first page. The session building MP/M from source had been seeding each
run by hand with page 0 of the previous run's `MPM.SYS` to get round it. Now
three chained GENSYS runs leave `SYSTEM.DAT` at 256 bytes, equal each time
to page 0 of that run's `MPM.SYS`, and all three `MPM.SYS` images are
byte-identical to the hand-seeded ones. DRI's LINK hit the same bug in its own
temporary file: linking MP/M's `BNKBDOS` under e4f7fd5 stopped at `DISK READ
ERROR: XXPROG.$$$`, a binary file, with the text converter not involved.

Positions come from the FCB the way 2.2's BDOS takes them, and the calls
around 20 and 21 were brought into line with them:

- a random read or write (33, 34, 40) leaves CR, EX and S2 at its record, so
  the sequential call after it reads that record again or writes it again,
  as the 2.2 manual promises. It used to go on to the next one;
- a read at end of file leaves CR alone. It used to step CR, so an append
  written after it landed a record past the end;
- CR = 128, which reading an extent's last record leaves, carries the next
  call into the next extent, and writing an extent's last record moves the
  FCB there at once (EX + 1, CR = 0), which is 2.2's `WTSEQ`;
- BDOS 36 counts S2 and a CR of 128. It computed `EX * 128 + CR`;
- open keeps the EX the caller set and clears S2, which is 2.2's `OPENFIL`.
  It forced EX to 0 and left S2 alone. A program has to zero EX and CR
  itself, as CP/M has always required, and CR was never reset by open. Open
  fails, `FFh`, for an extent the file has no records in, and sets RC to that
  extent's record count; it opened any extent it was asked for with RC = 128,
  so a program that finds a file's end by opening extents 0, 1, 2 ... until
  one fails - CP/M 1.4's way - never found it. Make of an extent above 0 of
  a file that exists opens it as it is, as 2.2's `FCREATE` adds an extent
  and touches no other: a CP/M 1.4 program extending a file makes the extent
  its open could not find, and make truncated the host file whatever EX said;
- a random record at or past 2^18, which no FCB can hold, is error 6, as
  CP/M 3 and MP/M II answer. It was read or written at `record * 128`, out to
  2 GB. 2.2 is stricter and answers 6 from record 65536 (8 MB) on; records
  65536 to 262143 are read and written here on purpose, for the MP/M II and
  CP/M 3 tools this emulator runs and for host files over 8 MB, as 4.9.0 read
  and wrote them. `docs/CPM_SUPPORT.md` lists this with the other deliberate
  departures from 2.2;
- a read after a write, or a write after a read, on one stream now has the
  seek between them that ISO C requires and nothing issued.

A text file with conversion is not 128 host bytes to a record; how its
records are found, read and written back is the first entry under Fixed.

### Fixed

- **A text file's records depended on where its host bytes fell, and a
  record rewritten in place corrupted the file.** Reading, a bare LF that
  converted at byte 127 ended the record there and the caller padded it with
  `^Z`, so every text reader took the file to end at that line; a CR LF with
  the CR at byte 127 came back as CR CR LF. Writing, a CR LF split across two
  records reached the host as CR LF, and a record that begins with `^Z` - a
  text file's last record, often - wrote no bytes and was answered 0xFF. And
  a record written anywhere but at the end put its host text over the old,
  shorter or longer: the classic append - read to the end, back up a record,
  write it again from its `^Z` - on a CR LF file wrote `APPENDED` LF and left
  the old last four lines after it (repro: 126 x, CR LF, 25 lines of `ab` CR
  LF); a record rewritten with less text left the rest of the old text after
  the new; a random read or write of a text file was raw host bytes at
  `record * 128`, which is not where that record's text is once LF has become
  CR LF; and BDOS 35 counted host bytes, so the record a program took for
  the last one was not.

  A text file with conversion is now held as the file a CP/M disk would
  hold: the host text converted, LF to CR LF, ending at the first `^Z`, padded
  with `^Z` to a record. Every read and write, sequential or random, is
  of that image; BDOS 35 counts its records. It is written back as host text,
  converted as `eol_convert = true` says - CR LF to LF, ending at the text's
  `^Z`, with nothing after it - whatever form the host file had before (see
  Changed: a CR LF file comes back all LF). That happens at once when
  the text from the changed line to the end is 64 KB or less - an append, a
  new file, any change to a small file - and otherwise at the file's close,
  at a disk reset, at the end of the run, at BDOS 48, before a search, a
  rename or a file size, and when SIGTERM, SIGHUP or SIGINT ends the run:
  on POSIX those three now close every file first, and the process still
  dies of the signal. A close whose change cannot be written back answers
  `FFh` and says so on stderr. Every FCB on one host file shares one image,
  whatever name or path it opened the file by. Two things follow that a disk
  would do differently, both in `docs/CPM_SUPPORT.md`: what a program writes
  after a text file's first `^Z` is gone once the file is closed and opened
  again, as no text reader sees it anyway, and a record written past the end
  leaves NULs in the gap. When those NULs, or a control character, land in
  the text of a file that opened as text only for what it holds, the host
  file is its records as a disk holds them, CR LF and padding included,
  which opens binary and reads back as written - host text with NULs in it
  opened binary the next time, one byte along for every LF. It is host text
  again once the text is.
  `tests/text_image_prop.py` checks every call against that definition over
  random LF, CR LF, `^Z`-ended and `^Z`-padded files whose line ends fall at
  every place around a record boundary, with new guest `tests/text_ops.asm`:
  300 cases in the suite, and 6,400 across eight seeds when this was
  written. Of its first 400 cases e497958 fails 306 and 4.9.0 371, and of
  400 made of sequential calls alone, 208 and 328 - measured with the model
  of the rule under Changed, all converted; against the "own style" model it
  first had, 310 and 372, 231 and 331.
  Measured with DRI's own tools on MP/M's sources, which are CR LF text:
  under e4f7fd5 RMAC reported errors in all nine modules it assembled, 104
  lines of them for `BNKBDOS` alone. Now PIP, RMAC and LINK rebuild
  `BNKBDOS.SPR` and `RESBDOS.SPR` byte-identical to the ones DRI shipped,
  and RMAC reports no error in any of the nine.

- **`cpm_disk.py delete` and `add` died with `UnicodeDecodeError` on any
  disk where one directory entry had an attribute bit set in its name.**
  CP/M keeps a file's attributes in bit 7 of its eleven name bytes - f1'-f4'
  are what MP/M's and CP/M 3's `SET X.COM [F1=ON]` sets, t1'-t3' are R/O,
  SYS and archive - and the BDOS compares names with them stripped. `delete`
  decoded the first eight bytes of every entry for the user as ASCII, so one
  file with F1 set stopped it whichever file it had been asked about, and
  `add` on hd1k deletes before it writes. `extract` on hd1k died the same way,
  and `list` skipped the file as unprintable, as though it were not there.
  Found by running MP/M's SET and then editing the image. Every command now
  compares names with the bits stripped and never decodes a raw name byte;
  nothing it rewrites loses the bits; `list` shows the attributes set, in a
  column after the four it always printed, so romwbw_emu and romwbw_disks,
  which read the name as the second field, see the same thing; and `delete`
  names them. Also: `add` on an SSSD image did not replace a file of the same
  name, as it does on hd1k, but wrote a second extent 0 beside it, which its
  own verify then refused.

- **`cpm_disk.py create --sssd` failed its own verify and never wrote an
  image.** The formatter filled the first 2 KB of track 2 with `E5` by
  physical offset. The directory is read through the sector skew, so its 16
  logical sectors are spread over the whole track, and the ones outside that
  2 KB read back as zeros - user 0, a name of NULs - in 20 of the 64
  entries, which `verify` reported as 220 errors. Every sector after the boot tracks is `E5` now, as a real FORMAT
  leaves it. romwbw_emu's `docs/DISK_FORMATS.md` and `docs/disk-images.md`
  and ioscpm's `KNOWN_PROBLEMS.md` say not to use it, and are out of date once
  this ships.

- **A file a guest created was written as text, whatever its name.** BDOS 22
  took `default_mode` as it stood, and `auto` is not `binary`, so the text
  converter ran on everything a program made: each record stopped at its first
  `^Z` and each CR LF became an LF. A 128-byte record of `A CR LF ^Z A...`
  written to a new `MK.COM` left a 2-byte host file, `A LF`. `auto` is the
  default, and five of the seven `examples/*.cfg` run with it - among them
  `assembler.cfg`, whose M80 workflow writes `.REL` files through BDOS 22.
  `auto` means "guess from the extension", which is what `README.md` says and
  what BDOS 15 does for the same name, and make does that now, after any mode
  rule for the name - a name on the text list by what is written in it, as
  the next entry says; a config that says `default_mode = binary` or `text`
  gets what it asks for as before. New guest `tests/fcb_io.asm` runs a script
  of BDOS file calls against one FCB, and every check for this section uses
  it.

  PIP, ED and WordStar make `NAME.$$$` and rename it when they are done, and
  `$$$` is on neither extension list, so the file is written as it comes and
  its real name arrives at BDOS 23. A rename to a name that opens as text now
  turns the host copy into host text - CR LF to LF, ending at the `^Z` - as
  the new name's configuration says: always, for a name a mapping, a mode
  rule or `default_mode` makes text with `eol_convert = true`; never, for a
  name that is binary or has `eol_convert = false`; and under `auto` when
  that loses nothing a text open would read back and the file is plainly text
  (by the rule in the next entry), so that DRI LIB's binary `X.$$$` renamed
  `X.LIB` is left exactly as written. Without this,
  `PIP U.TXT=T.TXT` of a two-line Unix file left 128 bytes of CR LF and `^Z`
  where 4.9.0 left the 12 it was given; now it is 12 again, and a 900-line
  file comes out byte-identical to its source.

  **Changed on the host, and deliberate:** a file a guest makes directly under
  an extension on neither list - `.HEX` from ASM, `.SYM` from RMAC, `.XRF`
  from XREF, members an unarchiver extracts as `.1ST` or `.CFG` - is now
  written as the guest wrote it, CR LF and `^Z` padding, and is read back
  that way. 4.9.0 wrote it as host text and read it back raw, so a binary
  under such a name - a `.$$$` temporary file, `$$$.SUB`, an archive member
  that was a program - was corrupted. A mode rule such as `*.HEX = text`
  gets host text for a name that is known to be text. A name on the text
  list is decided by what it holds; see the next entry.

- **Every name on the text list also names binary files, and auto read and
  made them all as text.** `.LIB` is a macro library to MAC and RMAC and a REL
  library to LINK and L80; `.BAS` is an ASCII program or a tokenized one, as
  MBASIC's `SAVE` chooses; `.DOC` and `.TXT` are what WordStar writes in
  document mode. DRI's own MP/M II build shows it: LIB makes `XDOS2.LIB` as
  `REL.$$$` and renames it, and LINK reading it through the text converter hit
  a `^Z` in its first record and stopped, `DISK READ ERROR: XDOS2.LIB`, unless
  the config said `*.LIB = binary`. Under `auto` a name on the text list now
  opens as text only when what it holds is text - no NUL but trailing
  padding, no control character but BS, TAB, LF, VT, FF, CR and ESC, the
  text ending in the last record, and UTF-8 unless its lines end in bare
  LFs - and opens binary otherwise, which loses nothing: the guest reads the
  bytes that are there. Of 3,796 distinct files on the RomWBW, MP/M II and
  CP/M tool disks, every REL file and REL library, tokenized program, WordStar
  document and Aztec C or ISIS library opens binary, and every one of DRI's
  macro libraries opens as text. `docs/file_handling_notes.md` has the rule. Made
  under such a name, a file is written as it comes, like a `$$$` file, and at
  its last close, at a disk reset or at the end of the run it becomes host
  text if it is text by the same rule - and, if any of it was written at
  random, only if its text reads back as written and does not end in NULs,
  since a random file's records have to stay what they are; so an `,A` save
  or a `.PRN` listing lands as host text as before, and a tokenized save or a
  library made directly keeps its bytes. Made or renamed, CP/M text with a
  Latin-1 or code page 437 character in it, which fails the rule only for
  not being UTF-8, is host text too when its text reads back as written: PIP
  `B.TXT=A.TXT` of an LF file with an `E9h` in it gives the same 26 bytes of
  LF text as 4.9.0 and e497958, where the rule alone left 128 bytes of CR LF
  and `^Z`. A WordStar document, whose `8Dh` LF soft returns would gain a CR,
  is kept as written. Microsoft's LIB-80 makes its work file `MYLIB.LIB`,
  opens it again at once and writes the REL library into it; 4.9.0 and
  e497958 wrote that through the converter, 17,694 bytes of a 20,736-byte
  library, and LIB-80's own listing of the result said `?Module name/number
  not found in file`.
  It is the library now, and lists its module. With the default config,
  RMAC, LIB and LINK now rebuild `XDOS.SPR`, `TMP.SPR` and `BNKXDOS.SPR` from
  MP/M II's NUCLEUS sources byte-identical to DRI's, and RMAC reads an LF copy
  of DRI's `Z80.LIB` as the macro library it is. A mode rule for the name
  still decides without looking.

  **Changed on the host:** MBASIC writes even a sequential file with BDOS 34,
  and a random write was raw, so the `SEQ.TXT` a program writes with `PRINT #`
  was CP/M text on the host under 4.9.0 and e497958 - 512 bytes of CR LF and
  `^Z` for 50 short lines. It is host text at its close now, 441 bytes of LF,
  and `LINE INPUT #` reads the same 50 lines back.

- **Search First and Next returned one directory entry per file, with EX = 0
  and RC at most 128, whatever the FCB asked for.** A CP/M directory has an
  entry per extent, and STAT and every lister that sizes a file by adding up
  its extents saw a 300-record file as 128 records. Now an FCB whose EX is
  `?` gets every extent (of the module S2 names, or of all of them if S2 is
  `?` too), and any other EX gets that extent of module 0 or nothing, which
  is 2.2's `GETFST` and `SAMEXT` with this disk's `EXM` of 0. A drive byte of
  `?` gets every extent whatever EX holds, since 2.2 then compares no byte
  of the FCB. A plain search, EX = 0, still returns one entry per file.

- **A read or write through an FCB the emulator held no stream for failed
  with `FFh`.** CP/M keeps an open file's state in its FCB, so a read after
  a close, after BDOS 13 or 37, or through a copy of an open FCB at another
  address goes on from where the FCB says. Here BDOS 20, 33, 34 and 40
  answered `FFh`; only 21 opened the file again. All five do now, without
  touching the FCB.

- **An FCB near the top of memory had the file calls write past the
  emulator's 64K.** BDOS 22 with its FCB at FFECh cleared bytes 13 to 31 of
  it, the last 12 of them past FFFFh in the host heap (AddressSanitizer:
  heap-buffer-overflow in `bdos_make_file`), and the other file calls read
  and wrote as far as R2 the same way. No CP/M program keeps an FCB there,
  above the BIOS, so a call whose FCB would run past FFFFh is refused with
  `FFh`. A DMA buffer near the top wraps to 0000h, as a Z80 address does,
  where the record copies ran up to 127 bytes past the end. New guest
  `tests/mem_top.asm`.

- **A mode rule did not apply to a file named on the command line or renamed
  by the guest.** Both are found through a table that took the mode from the
  extension alone, so under `*.TXT = binary` such an `X.TXT` opened as text
  and every other one binary.

- **A mapping with a host path did not decide the mode of the file a make or
  a rename of its name created at that path.** `N.TXT = n.txt binary` is
  the mode of the `n.txt` an open of `N.TXT` reaches, and it should be of
  the `n.txt` a make of `N.TXT`, or a rename of `D.$$$` to it, creates;
  BDOS 22 and 23 looked only at mode rules and `default_mode`. Under
  `default_mode = auto` a make of `N.TXT` holding `line one` CR LF `line two`
  CR LF `^Z` was guessed text by what it held and converted at its close,
  and the binary open after it read 18 bytes of LF text, not the record
  written; `default_mode = binary` with `N.TXT = n.txt text` left 128 bytes of
  CR LF and `^Z` padding. As old as 4.9.0. The mapping now decides when its
  host file - the first that exists, as for an open - is the file made or
  renamed to; a make still lands in the drive's directory, so a mapping to
  another file does not reach it, and the name's mode rule or `default_mode`
  decides.

- **A file made this run and renamed while it was still open was never
  converted**, whatever its new name's configuration said. The conversion a
  rename does cannot run under an open stream, and it was skipped for good:
  under `default_mode = text` and `*.$$$ = binary`, the config
  `examples/README.md` recommends, `D.$$$` made, written, renamed `N.TXT` and
  then closed stayed 128 bytes of CR LF and `^Z` padding, as it did under
  `default_mode = binary` and `N.TXT = text`. Such a file is now decided at
  its last close, or at a disk reset or the end of the run, as one made under
  its new name is: host text if the configuration makes the name text with
  `eol_convert`, and under `auto` for a name on the text list if what it
  holds is text. Nothing was lost before - the file read back as written -
  only its form on the host was wrong.

- **`CPM_BIOS_DISK=error` ended the run without closing any file.** Every
  other end of the run - BDOS 0, WBOOT, a jump to 0, end of input, a signal -
  closes every file first, so a text file's change still waiting in its image
  and a file made under a text-list name not yet decided reach the host. This
  `exit(1)` did not: `T.PRN` made, written `A` CR LF `^Z` and not closed
  before a BIOS READ stayed 128 bytes of CR LF and `^Z` where every other end
  leaves `A` LF. `tests/fcb_io.asm` has a `%` command for the call now.

- **`cpm_disk.py add` of an empty file wrote no directory entry**, so the file
  did not exist, and adding one over an existing file deleted that file and
  said "Successfully updated". It gets extent 0 with RC 0 and no blocks, as
  the BDOS's make leaves it. On hd1k this is older than 4.9.0; on SSSD it
  arrived with `add` replacing a file of the same name, above.

- **`cpm_disk.py add` never reused the blocks a delete or a replace freed.**
  It wrote every file in one run after the highest block in use, so on a
  241-block SSSD image a 100 KB file replaced twice beside a 10 KB one ran
  out - "needs 100 blocks and only 21 are left" - with 110 blocks in use. The
  run after the highest block is still where a file goes when it fits there,
  so every image built without that failure is byte-identical to before
  (romwbw_disks' 66 images for 3.5.1, 3.6.0 and 3.7.0-dev.14 are); when it
  does not fit, the file goes in the free blocks, lowest first.

- **`cpm_disk.py extract` and `delete` could not reach a name with lower-case
  letters in it**, which a program making a file with a lower-case FCB
  leaves, although `list` showed it: both upper-cased the name they were
  given, and `delete *.*` matched it by its listed name and deleted nothing.
  A name that matches exactly still wins; one that differs only in case is
  found when nothing matches exactly.

- **DRI's ED stopped before reading a key, with `DISK OR DIRECTORY FULL`.**
  The default FCBs at 005Ch and 006Ch started as zeros, and a name the command
  line did not give stayed eleven NULs. 2.2's CCP converts a first and a
  second name whether or not they are there and blank-fills what is missing,
  and ED starts `IF (FCB(1) = ' ') OR (FCB(17) <> ' ') THEN CALL FERR` - so
  `ED X.ASM`, with no second name, saw a second name of NULs and gave up with
  FERR's message, after closing an FCB it had never opened. 4.9.0 did the
  same. Both names are blank now when not given, and a `*` fills the rest of
  its field with `?`, as CONVERT does; it became `_`, with a warning. CP/M
  2.2's ED.COM now edits a file that did not exist and one that did, and its
  `NAME.$$$` renamed over the original is host text. `STAT *.*` answered
  `Invalid File Indicator` for the same reason, DRI's STAT taking the NULs of
  the second name for an indicator it did not know; it lists the files now.
  New guest `tests/cli_fcb.asm`.

- **A make over a file another FCB had open left the old file's records in
  the new one.** A CP/M program that makes a file of a name it has open keeps
  reading the old file through the FCB it had; here both FCBs wrote to one
  host file. A 40-line file opened by one FCB and made over by another, each
  then writing a record, was 928 bytes under 4.9.0 and 372 under e497958:
  the made file's line, a hole of NULs and records of the old file. A make
  now cuts the old file's text image loose, and that FCB goes on with it and
  writes nothing to the host. The host file is matched as a file - device
  and inode, volume and file index - and not only by its path string, since
  a file named on the command line keeps the spelling it was given
  (`./x.txt`, or `X.TXT` on macOS and Windows) and a make uses `x.txt`. Now
  the file is the made one, 10 bytes of LF text, under either spelling.

- **`cpm_disk.py add` said it had replaced a file it then failed to add.**
  On a disk too full for the new copy, `add` printed `(replaced existing
  A.BIN)` and then `Error: a.bin needs 150 blocks and only 141 are free`, and
  the old A.BIN was still on the disk - the delete was only on the image in
  memory, which an error does not write back. In a program using the disk
  object the file was gone. A directory without room for the new file's
  extents was found later still, after its data and first extent were
  written. Both are now checked, with the old copy counted out, before
  anything is reported or kept: a refused replace leaves the file as it was
  and says so.

### Changed

- **Configs that set `default_mode` now affect the files a program opens, not
  only the ones it makes.** A file's mode is the configuration's: the mapping
  that reached it if its line gave a mode, else a mode rule for the name, else
  `default_mode` when it is `text` or `binary`; only when all of that is
  `auto` is it guessed from the extension and, for a name on the text list,
  from the file's bytes. `default_mode` reached BDOS 22 alone, and an opened
  file was guessed at whatever it said, which is as old as 4.9.0 at least:
  under `default_mode = binary` an LF `T.TXT` read `a<>b<>~` through
  `tests/fcb_io.com` - converted - and under `text` a `.DAT` did not convert.
  **A config that sets `default_mode = text` now reads every file a program
  opens as text**, a `.COM`, `.OVR` or `.REL` included, and one that sets
  `binary` reads none as text: name what must be the other mode with a rule,
  `*.REL = binary` or `*.TXT = text`. `examples/README.md` says so, and the
  example configs that set it do: `simple_test.cfg` and `mbasic_tests.cfg` add
  `*.BAS = binary` for MBASIC's tokenized saves, which a text read would cut
  at their first `^Z` byte - or, converted, corrupt. `simple_test.cfg` also
  said the `tests/*.bas` files had CP/M line ends with `eol_convert = false`;
  they are LF, and `LOAD "PRINTSEP.BAS"` has answered `Line buffer overflow in
  10` since 4.9.0 at least. It converts now and loads and runs all three. The
  guess - by content, 8-bit text accepted at a close or rename, a file kept as
  its records once its text stops being text - is for `auto` alone: a file the
  configuration makes text stays host text whatever is written in it.

- **Line ends on the host are the configuration's, and a CR LF text file a
  program writes comes back all LF.** With `eol_convert = true` a text file
  reaches the host as its text CR LF to LF, ending at its `^Z`, with nothing
  after it, whatever line ends, `^Z` or padding the host file had: a CR LF
  file rewritten in place, appended to, or replaced by ED, PIP or WordStar
  through `NAME.$$$` comes back all LF, the lines no write reached included.
  4.9.0's converting writer wrote LF for the text it wrote and left the rest
  where it was, which is the corruption the first entry under Fixed
  describes; commits on the way to this release kept a CR LF file's CR LF,
  and a `^Z` and padding, as "the file's own style", and a file whose first
  line ended LF and later ones CR LF came back half and half. **To keep
  CP/M's CR LF on the host, set `eol_convert = false` or map the files
  `binary`**: the records then reach the host as the program wrote them,
  `^Z` padding and all. At a rename the new name's configuration alone says
  whether a file made this run is converted (the BDOS 22 entry under
  Fixed), and under `eol_convert = false` nothing is converted at a close or
  a rename either - a file made under a text-list name was, on the way here.
  A file only read, or whose writes changed nothing before its `^Z`, is not
  rewritten.

- **Writing costs more than it did in 4.9.0, reading less.** A text file's
  change is written back at once when the text from the changed line on is 64
  KB or less, so a program making a large text file rewrites its tail at every
  record, and a binary record is flushed to the host as it is written. Measured
  against 4.9.0: 5 MB made under `default_mode = text` in 5.6 s against 1.0 s,
  5 MB of binary records in 0.73 s against 0.05 s, and 5 MB of text read in
  sequence in 0.03 s against 0.19 s; linear in every case. Every text open
  holds the whole file in memory.

- **`cpm_disk.py add` pads a file's last block with NUL, not `^Z`.** The bytes
  past the last record are undefined in CP/M, so both are legal, but cpmtools'
  `cpmcp` writes NUL and every hd1k image RomWBW and romwbw_disks publish was
  written with it: a rebuilt image differed from its published self in exactly
  those bytes, 4608 of them in `hd1k_combo`. With NUL, romwbw_disks' 48
  artifacts rebuild byte-identical to what the `v0-romwbw-3.5.1` and
  `v0-romwbw-3.6.0` tags serve. (e4f7fd5)

## [4.9.0] - 2026-09-17

**`tests/test_results_final.txt` claimed the 8080 core fails its own
exerciser, and it has been wrong for the life of the repository.** Five lines,
in with the initial commit of 2025-12-12, recording a truncated run:

```
aluop nn......................  ERROR **** crc expected:9e922f9e found:08689e01
aluop <b,c,d,e,h,l,m,a>.......  ERROR **** crc expected:cf762c86 found:f7a4fa68
```

Nothing reads it. `tests/8080EXM.COM`, the file it names, is not in the tree —
`tests/8080/README.md` records removing that byte-identical duplicate. It stops
mid-group, after two ERRORs and before any result for `<daa,cma,stc,cmc>`, so
what it most resembles is a run that was interrupted. What it reads as, to
anyone who opens `tests/` and sees a file called *final*, is the current
verdict on the CPU.

Measured rather than assumed before deleting it. `tests/run_tests.sh --zex` on
this machine:

```
PASS  zexdoc (documented instructions) (groups complete: 67, no CRC mismatches)
PASS  zexall (all instructions)        (groups complete: 67, no CRC mismatches)
PASS  8080exm (8080 mode)              (groups complete: 25, no CRC mismatches)
104 passed, 0 failed, 2 skipped
```

Both skips are the platform pair the suite documents as unreachable here
(`x86_64-w64-mingw32-g++` not installed, and the Windows console harness needing
a real Windows console). The two groups the file reports as failing are among
the 25 that pass.

**`README.md` cut from 886 lines to 487, and two references split out of it.**
The habits removed were history (what a build from 2025-12-30 did, what an
earlier version of the Testing section said), justification (a 17-line argument
against tnylpo above the first instruction; 28 lines defending the `xattr` step
against Apple's published statement), and duplication — `## From Source`
re-argued what `docs/BUILDING.md` owns, `## Configuration Files` re-documented
what `examples/README.md` owns, and the Linux and macOS quick-start blocks were
byte-identical to each other. The BDOS/BIOS conformance tables and the memory
map are now `docs/CPM_SUPPORT.md`; the seven-bit console measurements are
`docs/console_seven_bit.md`. Both are linked from the README, which CLAUDE.md
designates the reference.

Four things the README asserted that the tree does not: `docs/cpm_disk_formats.md`
was cited as documenting the `cpm_disk` tool and contains no mention of it;
ioscpm's symlinks point at `../../../cpmemu/src/qkz80*`, three levels up, not
one; `.github/workflows/` was described as release.yml alone when `ci.yml` is
what runs the suite the same README relies on; and `util/` was described as the
disk utility alone when it also holds `unreleased.sh`, which CLAUDE.md tells
every session to run.

**`docs/BUILDING.md` corrected, now that the README points at it.** Its
"Install Locations" listed the library and headers under `sudo make install`;
they come from the separate `make install-lib`, and `make install` installs
`cpmemu` and `cpm_disk`. Staged both to a DESTDIR to check. Its "8080 Tests"
ran `tests/8080/TEST.COM` and `CPUTEST.COM`, neither of which exists — the
files are `8080pre.com`, `8080exer.com` and `8080exm.com`, and they need
`--8080`. Build Options gained `libs`, `install-lib`, `uninstall-lib` and
`unit`, and the STATIC=1 line now says it is refused on macOS. The Windows
troubleshooting entry named a `Visual Studio\2022\Community` vcvarsall path
where `src/do_build.bat` deliberately asks `vswhere.exe` instead.

`make lib` and `make shared` were *not* wrong and are unchanged: both are real
targets alongside `libs` (`src/makefile:136-138`).

**`docs/8kbasic.md` moved to `docs/archive/`.** It documents `altair_emu`,
which does not exist in this repository or in any of the four siblings, loading
a `~/mbasic2025/4k8k/8kbas.bin` that is in no checkout, through options
(`--tape-in`, `--tape-out`, `--mem`) that nothing implements. cpmemu has no I/O
ports at all, so its 88-2SIO/88-ACR port map describes hardware this emulator
does not emulate. Nothing linked to it. It keeps the Altair BASIC startup
questions and the cassette format, under a header saying none of it runs here —
`docs/archive/` already holds the Altair-era `BOOT_TRACK_ANALYSIS.md`.

**The rewritten README was audited, and it had invented a config file format.**
The `## Configuration Files` example was an INI file with `[system]`, `[files]`,
`[drives]` and `[devices]` headers. There are no sections: `load_config_file`
wants an `=` on every non-comment line and answers a `[...]` line with
`Config line N: invalid format (missing =)`. Run as printed, four of its
thirteen lines were errors. The mode token is also space-separated, so
`results.dat, binary` registered a host path with a comma on the end. Replaced
with the flat form `examples/*.cfg` actually use, and run to confirm it parses.

Also from that audit: `make -C src` leaves the binary at `src/cpmemu` and the
README then said to type `cpmemu program.com`; BDOS 41-47 are not implemented,
where the text said "0-48 ... with 28-30, 38 and 39 as stubs"; two of the six
seven-bit read sites are the Reader device rather than the console; and
`docs/console_seven_bit.md` printed one paragraph twice, the second copy under a
heading presenting it as new.

**The docs the README now delegates to were audited too**, and two taught
recipes that do not work.

`docs/file_handling_notes.md` had a "Directory Mappings" section teaching
`*.BAS = /home/user/basic text` as a way to find files in a directory. A host
path with no `*` is used verbatim (`expand_unix_pattern`), so every `.BAS`
resolved to the directory itself. `examples/README.md` - the reference the
README designates - lists that shape under "Forms that do not work". Measured:
the mapping registers as `'*.BAS' -> '/tmp/dm/basic'`. Rewritten as pattern
mappings, with the no-`*` rule stated. Its search order also omitted the
configured-drive step, which is the one that changes the answer because a
configured drive is confined and never falls back.

`examples/README.md` said to fix a relative `program` path by putting `cd`
after it. `program` is resolved in `main()` after the whole file is read, so a
`cd` anywhere has already taken effect - which the same section says correctly
two paragraphs earlier. Absolute path only.

`docs/cpm_disk_formats.md` opened "the disk image formats ... used by the
emulator" above 77 lines of IMD and SIMH parsing; cpmemu reads no disk image at
all. It also credited BIOS-level emulation to an `altair_emu`, the same
phantom program `docs/8kbasic.md` was archived for, and carried a table of
files under `~/in/cpm2/` that exist on no machine here. Reframed as background,
phantom removed, personal section deleted. Its CP/M memory map now says it is
standard CP/M rather than this emulator, whose map is `docs/CPM_SUPPORT.md`.

Smaller: `docs/macos-signing.md` said "these five" over a list of six secrets;
`docs/qkz80_interrupts.md` documented `--int-rst=N` without saying `--int-cycles`
forces IM 1, where it does nothing; `docs/BUILDING.md`'s local fpm recipe
packages less than the released one; and `tests/run_tests.sh --help` quoted two
absolute pass/skip counts that were each off by one.

`todo.txt` is back to "There are none", after three items rather than one. The
first asked for this repository's copy of a script to be replaced wholesale by
ioscpm's; the script is deleted instead. The other two are below, and they
travel at different speeds, which is the whole of why `util/unreleased.sh`
exists: the packaging change reaches nobody until a release is cut, while the
`qkz80_MK_INT16` edit is in four consumers' next build whether or not one is.

### Fixed

- **`ComboDisk` read and wrote file data 16,384 bytes before the block numbers
  said.** The directory was found correctly, so `list` looked right while
  `extract` returned the wrong bytes and `add` wrote over a neighbouring file.
  Covered by 84 new checks in `util/test_cpm_disk.py`.

- **`add` on a combo refused any file over 16,384 bytes.** `ComboDisk` wrote a
  single logical extent where `Hd1kDisk` already handled multi-extent files
  correctly. `ComboDisk` is a subclass of `Hd1kDisk` at an offset now, so there
  is one implementation: files of any size that fit the slice round-trip, and
  both classes refuse one that would run past the end of the disk rather than
  growing the image.

- **`qkz80_MK_INT16` built an `int` and handed it to a `qkz80_uint16`.** Both
  operands of `qkz80_uint16(...) << 8 | qkz80_uint16(...)` promote to `int`, so
  the macro's type was `int` and each of the five places that assign the result
  to a `qkz80_uint16` narrowed. One `qkz80_uint16()` around the body fixes it.
  There were thirteen warnings rather than the two `todo.txt` named:
  `qkz80_reg_pair.h:32` and `:35` once per translation unit that *includes*
  that header, five each - not the same set as "calls `set_low()`" - plus
  `qkz80.cc:178`, `:312` and `:406`. Measured on macOS 26.6.2 arm64 with Apple
  clang 21.0.0 at the makefile's flags plus `-Wconversion`, over the six
  sources `src/makefile` compiles plus `tests/unit_8080.cc`: 145 before, 132
  after, thirteen removals and no additions. `make -C src` showed none of it
  and still shows none, because `-Wimplicit-int-conversion` is not in `-Wall
  -Wextra` - which is why this was loud downstream and silent here. Over the
  makefile's six sources alone it is 137 before and 126 after, so
  `src/makefile`'s note that `-Wconversion` "adds 125 more" was already stale
  by twelve when this fix took eleven off; it now says 126. The value does not
  move and neither does the emitted code: all six object files and the linked
  `cpmemu` are byte-identical before and after. `romwbw_emu`, which filed the
  item, goes from 8 warnings over its `src/` objects and 4 over its test
  programs - the 8 and 12 `todo.txt` recorded - to none.

- **`README.md` and `CLAUDE.md` were wrong about how an edit here reaches
  romwbw_emu.** Both said it links `libqkz80.a`, so an edit arrives only once
  that archive is rebuilt. True of `qkz80.cc`; false of a header, which is what
  the fix above is. romwbw_emu compiles `qkz80_reg_pair.h`'s inline bodies into
  every one of its object files, which is where the eight warnings came from
  and why they go with no archive involved. `CLAUDE.md` tells a session to read
  that README section before touching qkz80's public surface, so the section
  that would have been read now also names romwbw_emu's warning set and says
  which of the four ways it resolves qkz80 reach this working tree at all.

### Added

- **`--slice N` reaches every slice of a combo**, 0 through 5, where only the
  first was addressable before. `romwbw_emu`'s CLAUDE.md documents this as the
  reason `cpm_disk.py` replaces cpmtools, whose libdsk cannot address past 8 MB
  from the start of a file.

- **The `.deb`, the `.rpm` and the macOS archive carry `cpm_disk`.**
  `src/makefile:209` has installed `util/cpm_disk.py` as `$(BINDIR)/cpm_disk`
  since 8b16142 (2025-12-28), the commit that added the script - sixteen days
  after the `.deb` and the `.rpm` first shipped, in the initial commit d43afea
  (2025-12-12) - and no package has ever carried it: `git log -S cpm_disk --
  .github/workflows/release.yml src/CMakeLists.txt packaging/` is empty. So
  `make install` and an installed package have put different sets of programs
  on `PATH` since 2025-12-28 - and the two `ComboDisk` fixes above had no
  channel to anyone who installs rather than builds. `release.yml`'s staging
  step copied thirteen files in seven `cp` commands and not that one;
  `src/CMakeLists.txt`, which `cpack` re-runs to build the macOS archive rather
  than staging it by hand, installed the binary, `libqkz80.a` and the seven
  headers. One `install -m 755` line and one `install(PROGRAMS ... RENAME
  cpm_disk)`. Measured with cpack on macOS 26.6.2 arm64: the archive goes from
  13 entries to 14, `bin/cpm_disk` is 0755 and byte-identical to
  `util/cpm_disk.py`, and `cpmemu` comes out of the build byte-identical with
  the rule and without it, so the release job's check that the archived binary
  is the signed one has nothing new to catch. Not in the Windows MSIX, which
  bundles no interpreter and has no way to declare a dependency on one.

  Asserted rather than left to be noticed, which is how it went unnoticed:
  `release.yml` now checks `dpkg-deb -c`, `rpm -qpl` and the archive listing
  the macOS job already printed for both programs, and that `cpm_disk` is
  `-rwxr-xr-x` in all three - a path check cannot see the one property
  `install -m 755` and `install(PROGRAMS)` exist to set. That job runs on every
  push to `main`, not only on a release, so a payload that goes missing again
  is a red push - which is also how the first version of the macOS check was
  caught building an `-E` pattern out of a version string containing `+`. And
  `ci.yml` runs `util/test_cpm_disk.py`'s 26 tests, which nothing ran before -
  not `tests/run_tests.sh`, not `ci.yml` - although they are what covers the
  two `ComboDisk` fixes.

- **`python3` is a `Recommends:` of the `.deb` and the `.rpm`, not a
  `Depends:`.** The emulator needs no interpreter and the control file has
  carried no `Depends:` line at all; `cpm_disk` is an adjunct most users will
  never run. The deciding fact is `README.md`'s own install instructions, `sudo
  dpkg -i` and `sudo rpm -i`: neither resolves dependencies, so a hard
  requirement would make `rpm -i` refuse the emulator outright on a machine
  with no Python and leave `dpkg -i` with it unpacked and unconfigured. A weak
  one costs those users nothing, and `apt install ./cpmemu_amd64.deb` and `dnf
  install ./cpmemu.x86_64.rpm` honour it. The flags are `--deb-recommends
  python3` and `--rpm-tag 'Recommends: python3'`; fpm has no
  `--rpm-recommends`. Measured with fpm 1.18.0 here: the generated control file
  reads `Recommends: python3` and has no `Depends:` line, and fpm writes
  `AutoReqProv: no` unless `--rpm-autoreqprov` is passed, which this job does
  not, so the shebang adds no requirement of its own. The `.rpm` half was read
  out of fpm's `templates/rpm.erb` and not built - there is no `rpmbuild` on
  this machine - and the next push to `main` is what builds it. What the script
  wants is Python 3.7: it imports `sys`, `os`, `struct` and `argparse` and
  nothing else, and the two floors are f-strings and
  `add_subparsers(required=True)`. Its 26 tests pass under Apple's 3.9.6 and
  under Homebrew's Python. macOS ships no Python of its own and a tarball can declare
  nothing, so `docs/BUILDING.md` says in prose what a tarball user needs.

### Changed

- **One assembler, `um80`, instead of whichever of two was installed.**
  `tests/run_tests.sh` took `pasmo` if it was on `PATH` and `z80asm` otherwise,
  and skipped 42 checks - about two fifths of the suite - when neither was.
  It now takes `um80` and `ul80`, this project's own assembler and linker, and
  nothing else. Nothing was wrong with the old tools' output: this file already
  records `tests/sectran.asm` assembling byte-identical under each. The problem
  is that two tools for one job means the program that assembled the 13 guests
  depended on the machine, and the third outcome - neither installed - was a
  green tick over a suite that had not run. On the machine this was written on
  it was the third outcome: the drive mapping group had been skipping here, and
  now reports 101 passed, 0 failed.

  The 13 sources needed two changes each, both of which `CLAUDE.md` now states
  as rules. Each gained a `.z80` directive, without which `um80` is an 8080
  assembler and the first `LD` fails the file. Each lost its `org 0100h`:
  `ul80` bases a relocatable code segment at 0100h already, so the ORG stacked
  on top of that base and put the code at 0200h. Measured on `tests/drv_read.asm`
  - 128 bytes without the ORG, 384 with it, of which the first 256 are zero.
  It ran anyway, because CP/M loads the whole file at 0100h and the Z80 slides
  through 256 NOPs into the code, which is why nobody had noticed.

  `.github/workflows/ci.yml` installs it with `pip install um80` on both
  runners, through `actions/setup-python` rather than the runner's own
  interpreter: ubuntu-24.04's system Python is PEP 668 externally-managed and
  refuses a plain `pip install`. Both `--require` jobs were re-run locally in
  their CI configuration before this landed.

### Removed

- **`tools/check-shipped-disks.sh` asked a question this repository has no part
  in.** It checks whether the disk image a user downloads carries the current
  R8/W8, by reading three GUI ports' catalog pins. Its `ports` table is exactly
  `ioscpm`, `cpmdroid` and `z80cpmw`, and cpmemu is not in it; the only
  occurrence of the string `cpmemu` in its 467 lines is the header comment
  naming the five repositories that carry a copy. This repository tracks no
  `.img` or `.dsk` file, nothing under `src/` names RomWBW or a disk catalog,
  and no package it publishes contains a disk image or a ROM. Run from here it
  reads three sibling working trees and reports on them — which it can only do
  at all on a machine that happens to have them checked out alongside this one.
  No CI job ran it, and no document in this tree told anyone to.

  The copy existed for the reason its own header gives: "this script is
  identical in cpmemu, romwbw_emu, cpmdroid, ioscpm and z80cpmw ... Edit one,
  copy to the rest." That is a propagation rule, not a reason this repository
  needed the check, and `todo.txt` had been carrying what it cost — cpmemu's
  copy was the furthest behind of the five, it exited 1 for ports that were all
  correct, and the repair on offer was to copy ioscpm's over it. That would have
  made this copy accurate and left it exactly as unused, so the item is answered
  by deleting the file rather than by syncing it, and `todo.txt` ends shorter
  than it started rather than longer.

  What this does not do. The four sibling copies are untouched, and the question
  the script exists for is unchanged: the ports that actually ship disks still
  carry it, and `romwbw_emu/todo.txt` still owns it family-wide. Two documents
  outside this tree — `romwbw_disks/docs/FINDINGS.md` and
  `romwbw_disks/docs/CLIENT_MIGRATION.md` — describe the script as living in
  five repositories and now describe four; correcting them belongs in those
  repositories. `tools/` was this file and nothing else, so the directory goes
  with it.

## [4.8.1] - 2026-09-10

The emulator is not touched. Nothing under `src/` moved between v4.8.0 and this
release except the two version constants, so the program, `libqkz80.a` and
`libqkz80.so` in the 4.8.1 packages are built from the sources 4.8.0 shipped.
That is measured rather than assumed: the `.deb` CI built from `4753e51` and the
published `cpmemu_4.8.0_amd64.deb` have byte-identical payloads on both amd64
and arm64 — the binary, the `.so`, the `.a`, all seven headers, `README.md`,
`LICENSE` and `qkz80.pc` alike — and they stayed identical across an
`ubuntu-24.04` runner image change, 20260823.283.1 to 20260907.300.1. Four
things do differ in 4.8.1: `README.md`, for the reason this release exists;
`qkz80.pc`, now that `LIB_VERSION` reads 4.8.1; the `control` version field; and
fpm's generated `changelog.gz`, which carries the version and the build time and
so differs on every build. The suite on `4753e51` is 102 passed, 0 failed, 4
skipped on Linux, 101/0/5 on macOS and 28/0 for the Windows console cases —
CI run 34281968231, the first release-time figures that come from a machine
other than the one they were written on.

`todo.txt` went the wrong way, in the release after the one whose entry opened
`todo.txt` is empty: 24 lines and no items at v4.8.0, 75 lines and one item now,
52 lines added and 1 removed. That item is a ticket rather than a fix, which is
what `CLAUDE.md` calls moving work rather than doing it. It is tagged `[ANY]`
and nothing blocks it; the repair it prescribes — taking `ioscpm`'s copy of the
script whole — is an edit in five repositories and is not done here. Two of its
measurements had already rotted and are corrected in the item rather than
restated here.

### Fixed

- **The gate exited 1 for three ports that were all correct.** The v0 migration
  deleted the `RELEASE_TAG` constants and put a compiled-in index URL in their
  place, so `pin_of` — which strips comment lines, and so could not even find
  the prose explaining what had replaced them — found no quoted `vX.Y.Z` in
  `ioscpm`, `cpmdroid` or `z80cpmw` and reported `NO PIN FOUND` for all three.
  The whole family was failing a gate for having done the right thing, which is
  worse than no gate. The repair already existed in `cpmdroid`'s copy and had
  never been carried across: an `index-v0` port kind that asks a migrated port
  an answerable question instead — does the source still name the v0 index, is
  the legacy pin really gone, and does that index still publish the RomWBW
  release this build's bundled ROM declares, read out of the ROM binary at
  `0x103` rather than out of any constant. One table entry was also pointing at
  `z80cpmw/DiskCatalog.cpp`, where the old pin used to live, instead of
  `z80cpmw/CatalogV0.cpp`, where the index URL is, and would have failed even
  after the kind was corrected. Both failure paths were driven rather than
  argued, by injecting them into that file and restoring it.

- **A run that inspected no package ended on a sentence that read as a pass.**
  Every run closed with "every artifact found agrees with its own tree", which
  is still true after inspecting zero packages and reads as a verdict on the
  half that never ran. Nothing was wrong with the scan: `artifacts_for()` globs
  local build paths — `dist/`, `bin/Release/`, `app/build/outputs`, `build/`,
  `DerivedData` — and MSVC, the Android SDK and Xcode are three different
  machines, so no one machine has all three packages and most have none. Found
  nothing and checked nothing simply read the same. There are three endings now,
  and for zero packages it says in as many words that this is not a pass of the
  artifact half, and names the paths it looked under. Verified four ways: no
  artifact present, `--tree-only`, a planted artifact naming the v0 index
  (counted, exit 0), and a planted artifact that does not (`ARTIFACT PREDATES
  THE MIGRATION`, exit 1).

- **`tools/check-disk-pins.sh` was named for something the script cannot do.**
  It pins nothing: it opens a built package, reads a version string whoever
  built the package had already compiled into it, and says whether that string
  names the newest published disk images. The only thing it writes is one
  `mktemp` scratch directory — no `sed -i`, no edit of any source. The name cost
  a real conversation: asked to add the script to a release workflow, the
  reasonable reading was "you want to freeze a version", and freezing a
  dependency is a thing this family has already decided against. It is
  `tools/check-shipped-disks.sh` now, moved with `git mv` so history follows,
  with every live pointer moved with it and dated entries in this file
  deliberately left alone. Behaviour is unchanged, checked rather than assumed:
  the committed pre-rename script and the renamed one were run from the same
  directory and their output is identical once the script's own name is masked.

### Documentation

- **`README.md` told users that romwbw_emu pins the qkz80 core it compiles. It
  has not since 2026-09-01, two days before v4.8.0 was tagged.** "Who else
  compiles qkz80" said romwbw_emu's `release.yml` and `test.yml` check out a
  pinned `CPMEMU_REF`, `9a94e8d` at the v4.7.0 tag, and concluded that the core
  its CI compiles is the one this release ships. `d18e374` removed every pin in
  that repository — "this workflow pins none of what it installs - not fpm, not
  emscripten, not the cpmemu clone that supplies the Z80 core. That is a
  decision, not an oversight" — and both workflows now run a bare `git clone
  https://github.com/avwohl/cpmemu.git`. So it is not two of the three siblings
  that have no version gate, it is all three, and none of them follows a tag:
  what they compile is whatever `main` holds when their CI next runs. The true
  statement is the more alarming one, which is why it is worth a release —
  `README.md` ships inside the `.deb` and the `.rpm`, so the correction reaches
  a user only in a package. `CLAUDE.md` carried the same claim in "The rule that
  is easy to miss", where being out of date is worse, and is corrected with it.

## [4.8.0] - 2026-09-03

`todo.txt` is empty. It had three items; two are answered here and the third —
a person pressing keys on four terminal programs — was never a `todo.txt` item
at all and is in [`MANUAL_CHECKS.md`](MANUAL_CHECKS.md), where that file's own
header always said it belonged.

The change that made the rest possible is the first one: there was no CI job
running any test, on any platform, so nothing in this tree had ever been checked
by a machine other than the one the change was written on. There is one now, and
it found two bugs within the hour — one in code nobody had ever executed and one
in code everybody had.

The process rules that used to sit in `todo.txt`'s header — what belongs there,
what belongs in `CHANGELOG.md`, what belongs in `MANUAL_CHECKS.md`, the tag
convention, the commit style, the qkz80 sibling-project trap — are now in
`CLAUDE.md`. They were rules, not work, and they were the reason the file kept
growing while the list of open items did not shrink.

### Added

- **A test workflow: `.github/workflows/ci.yml`.** `release.yml` builds and
  packages and runs no test suite, so this is the first CI that runs anything.
  `ubuntu-latest` and `macos-latest` run `tests/run_tests.sh`; `windows-latest`
  builds `cpmemu.exe` with MSVC and runs `tests\win_console.bat`. The
  exercisers are a `workflow_dispatch` job. That job had never been run at all
  until it was dispatched here: **105 passed, 0 failed, 1 skipped** — the whole
  default suite plus zexdoc, zexall and 8080exm, 159 instruction groups between
  them with no CRC mismatches. The skip is the Windows console harness, one of
  the two platform skips `--require` exempts; quoting the line without it would
  be the very thing this release is about. It took 6m23s on an ubuntu runner rather than the
  about-18-minutes measured on the machine `run_tests.sh` was written on.

- **The Windows console cases ran, for the first time anywhere: 28 passed, 0
  failed.** `tests/win_console.cc` had been written, shipped and carried through
  three releases without one of its cases reporting a verdict. Twenty-five
  of the twenty-eight existed already; three are new here. All five that
  `todo.txt` singled out pass — the four that set the console input code page
  (an `E0` character under 437, two of them in a row, a three-byte UTF-8
  character under 65001, and a surrogate pair) and the one that sends a
  `CTRL_BREAK_EVENT` and checks the console mode is put back. The seven-bit
  expectations they encode are confirmed rather than merely asserted.

  The reason they had never run is worth recording, because it is not "nobody
  had a Windows machine". `tests\win_console.bat` named one absolute path —
  `...\Visual Studio\18\Community` — and printed `SKIP` when it was not there.
  The only machine that could ever run these is a CI runner, and the
  `windows-latest` image is `windows-2025-vs2026`, which carries Visual Studio
  Enterprise 2026 at `...\Visual Studio\18\Enterprise` and no other. The same
  version directory, a different edition — which is why the fix is `vswhere.exe`
  and not a bumped version number in the path. The one machine that could do the
  job was the one guaranteed to decline it, and a skip exits 0. Both that file and
  `src/do_build.bat` now ask `vswhere.exe`, which ships with every Visual Studio
  installer since 2017.

- **`tests/run_tests.sh --require`**, and `CPMEMU_REQUIRE_ALL=1` for the same
  thing. A skip for want of a tool is a failure under it, named, with what to
  install. The two platform skips are exempt, because no install makes a pty
  harness run on Windows, and so are the opt-in exercisers.

- **`CLAUDE.md`**, and **`docs/macos-signing.md`**.

### Fixed

- **A polled guest hung at the end of redirected input on Windows.** The POSIX
  side had fixed this and written down why; the Windows side still had it, in
  all three redirected shapes, and none of the 25 cases could see it.
  `stdin_has_data()` answered "a byte will come back" rather than "a read will
  not block": a regular file at EOF returned `pos < len`, and a pipe whose
  writer has closed and `NUL` both fail `PeekNamedPipe`, which was read as "no
  input". BDOS 6, BDOS 11 and BIOS CONST all gate their read on that call, so
  the read was never attempted, `note_console_eof()` never counted, and the
  1024-read give-up could never fire. The guest polled until something killed
  it.

  Measured rather than argued: with the old function put back on a branch of its
  own, the new case times out on the runner — `the emulator had to be killed: it
  never finished`, with the other 25 still passing — and with the fix it passes.

  A regular file is now readable whether or not anything is left, an open empty
  pipe is not, and a `PeekNamedPipe` failure of `ERROR_BROKEN_PIPE` is, which is
  what POSIX `select()` says of a pipe with no writer. A character device is not
  one answer but two: `NUL` reads 0 at once and is readable, while a serial line
  with the default `COMMTIMEOUTS` — every field zero, meaning wait forever —
  would block, and blocking is what BDOS 6's polled form and BIOS CONST promise
  never to do. `GetCommState` tells them apart and `ClearCommError` answers for
  the comm port without reading from it, so `cpmemu prog.com < COM1` does not
  trade one hang for another. A handle `GetFileType` cannot classify at all,
  which is what a service or a `DETACHED_PROCESS` is handed, is readable too: a
  read on it fails at once, and that is end of input.

  `tests/win_console.cc` can now give a guest a pipe — the write end is filled
  and closed before the emulator starts — because the `ERROR_BROKEN_PIPE` branch
  had no test on any platform. "polled input arrives from a pipe too" and "a
  polled reader whose pipe is closed is stopped" are the two that reach it.

- **A CP/M `DIR` depended on the host filesystem.** `platform::list_directory()`
  returned `readdir(3)` order on POSIX and `FindFirstFile` order on Windows.
  Neither is promised: ext4 hands back hash order, and NTFS sorts, so the same
  drive directory listed differently on Linux and Windows and differently on two
  Linux machines. Both platforms now sort by name in byte order, and
  `os/platform.h` states it as a contract.

  Found by CI on its first run of the 42 assembler-gated checks: "drive: search
  scopes to the drive" passed on the machine it was written on and failed on a
  GitHub ubuntu runner, because the test was asserting an order nothing
  guaranteed. Its two files are now created in reverse-alphabetical order, so
  the check can tell a sort from a filesystem returning creation order — it
  could not before.

- **Two Windows raw-mode guards the POSIX side has and this one did not.**
  `enable_raw_mode()` ignored what `GetConsoleMode()` returned and claimed a
  mode to restore anyway, so a failure would have written mode `0x0080` to the
  console on exit — no line input, no echo, and a shell to reset by hand.
  `disable_raw_mode()` cleared its "there is something to put back" flag after
  restoring, which on Windows is raced by design: `atexit()` runs it on the main
  thread and the console control handler runs it on a thread the OS makes.
  Neither is reachable by any case, which is why the first run passed without
  finding them.

### Documentation

- **CI ran 60 of 102 checks and reported success.** The first version of
  `ci.yml` did not install an assembler, so the 42 checks behind that gate
  skipped and the job was green. That is the failure this workflow exists to
  prevent, so it is fixed twice: the tools are installed *and* `--require` says
  a missing one is a failure, because an install that quietly stops working
  would otherwise be absorbed by a skip all over again.

  `--require` then had to be taught about three more places it could not see.
  `CPMEMU_SKIP_OK` allows a named skip through, which is how the macOS job
  requires everything except the mingw cross-compile — installing a Windows
  cross-compiler on a Mac to repeat a check the ubuntu job already does buys
  nothing, and running that job without `--require` at all would have let a
  broken `brew install` hide 42 checks. Worse, `--require` was blind to the two
  sub-harnesses: `pty_console.cc` skips its whole run when no pty can be opened,
  and folding its counts in without registering the skip meant 42 checks — the
  entire reason the macOS job exists — could vanish under a green tick.
  Measured by forcing that branch: "60 passed, 0 failed, 5 skipped", exit 0.
  And `--require` never handed the rule down to `tests\win_console.bat`, so the
  whole `CPMEMU_REQUIRE_MSVC` chain was reachable only from `ci.yml`; from
  `run_tests.sh` on a Windows box with no Visual Studio it skipped and exited 0
  having run none of the console cases.

- **macOS notarization is written, gated, and has never run.** `release.yml`
  imports a Developer ID certificate, signs with `--options runtime
  --timestamp`, and submits to `notarytool --wait`, all behind two job-level
  gates that are false today because the secrets do not exist — so the job runs
  exactly as before. `docs/macos-signing.md` lists the five secrets and how to
  produce each.

  What remains is not a purchase. This entry first said it was, which was
  wrong: the project ships an app through the App Store and uses TestFlight,
  neither of which is possible without a paid Apple Developer Program
  membership, so the membership has been there all along. What is genuinely
  missing is a **Developer ID Application** certificate, which is a different
  certificate from the Apple Distribution one that signs store and TestFlight
  builds — the store signs its own copy and runs equivalent checks of its own,
  and none of that carries over to a tarball distributed outside it. The same membership covers it at no
  extra cost; it has to be created in the account, exported with its private
  key, and then the signing path has to be run for the first time.
  `MANUAL_CHECKS.md` carries it, because it needs a person on a Mac signed in
  to that account — and one step needs a role only a person holds. Three traps
  are written down there and in `docs/macos-signing.md` rather than left to be
  hit: only the **Account Holder** can create a Developer ID certificate, which
  Admin cannot and which Apple's own overview page misstates; there is a budget
  of five per team with no self-service way past it; and the App Store Connect
  API key must be a **Team** key, because Apple does not permit Individual keys
  to use `notarytool` at all.

  A step after packaging checks the archived binary's `CDHash` against the
  signed one, because `cpack` re-runs the CMake install rule rather than copying
  the file, and a rewrite would invalidate the signature and orphan the ticket
  silently.

  The honest limit is written down rather than discovered later: a notarization
  ticket **cannot be stapled to a bare Mach-O executable** — `stapler` takes
  disk images, flat packages and bundles — so this release would be notarized
  and unstapled, and Gatekeeper would look the ticket up online. That covers
  every user except one downloading through a browser while offline. Covering
  that one means shipping a `.pkg` or `.dmg`, which is a decision about what the
  download is.

- **macOS `tar` does propagate `com.apple.quarantine`, and Apple's
  documentation says it does not.** `README.md` has claimed the propagation for
  some time and a user's install instructions rest on it, while Apple's
  Developer Technical Support states, in the pinned forum answer on trusted
  execution, that "Unix-y unarchiving tools, like `tar` and `unzip`, don't
  propagate quarantine to the unarchived files". Measured on macOS 26.5.2, on a
  runner, `tar` does propagate it: an attribute written onto a `.tar.gz` after
  the archive was built lands on the file extracted from it. The README is
  right; the note now says so and says what was measured.

  A second case was measured in the same step — an attribute present on a file
  when it is archived survives into the extracted copy — and it is *not* a
  second contradiction of Apple. That one is libarchive storing and restoring an
  extended attribute across a round trip, which is a different mechanism from
  the propagation Apple's sentence denies. The workflow comment anticipated as
  much before it ran. Two measurements, one of which bears on the claim.

## [4.7.2] - 2026-09-01

Two open items from [`todo.txt`](todo.txt), which is down from five items to
three. Two of the `todo.txt` pointers below are answered here rather than in
`todo.txt`, where the items no longer are — the SECTRAN bug under v4.7.1 and the
eight-bit decision under v4.7.0. The other pointers in this file are still open
work. `src/cpmemu.cc` moves by 37 lines added and 1 removed, of which 12 are the
fix, 24 are the comment explaining it and one is blank; the removed line is the
`case BIOS_SECTRAN:` label leaving the stub group, not deleted logic. The tests
are the bulk of the change.

### Fixed

- **BIOS SECTRAN did not set HL, and clobbered A.** It is documented to take BC
  as the logical sector and DE as the translate table and to return the physical
  sector in HL, but it shared the `CPM_BIOS_DISK` stub group with
  HOME/SETTRK/SETSEC/SETDMA/READ/WRITE, which sets only A — so it had both
  halves of its contract backwards. Measured before the fix, with a guest that
  loads HL with `DEAD`, sets BC = 0005 and DE = 0 and calls `0FE30h`: HL came
  back `DEAD` where a real BIOS answers `0005`, and A came back `00` under `ok`
  and `01` under `fail`, overwriting a `5A` the guest had put there. It now
  answers HL = BC when DE is 0, else the byte at DE+BC with H = 0, and does not
  touch A. Nothing called it, which is why it went unnoticed since before the
  changelog; `tests/sectran.asm` is the first caller in the tree's history.

  It also leaves the stub group, and that is a behaviour change worth reading
  twice: SECTRAN is arithmetic over guest memory and reaches no media, so there
  is no failure for `CPM_BIOS_DISK=fail` to report and nothing unimplemented for
  `=error` to refuse. All three modes now give the same answer, and `=error` no
  longer ends the run on a table lookup — measured, it used to exit 1 printing
  `FATAL: Unimplemented BIOS disk function at offset 48` before the guest got
  HL back at all. Anyone using `=error` as a blanket tripwire for "the guest
  touched the BIOS disk entries" loses SECTRAN from that net. The group still
  stops a guest at the first call that would actually touch a disk.

### Added

- **`tests/sectran.asm` and seven checks, none of which existed.** The guest
  calls SECTRAN through the jump table and prints what it answered; the command
  tail picks the case. It is assembled at test time by both `pasmo` and
  `z80asm`, byte-identical under each, so the assembler gate goes from 35 checks
  to 42. Two of the seven are there because the other five were not enough: `W`
  carries DE+BC past `FFFF`, and `A` prints the accumulator rather than HL.
- **Nine cases in `tests/pty_console.cc` pinning seven-bit console input.**
  Five cover the mask — one per console read site, plus a pipe twin of the
  BDOS 1 case, because a pty case alone cannot tell this emulator's mask from a
  line discipline that strips the bit. Measured: an emulator built with `ISTRIP`
  set *and* the BDOS 1 mask deleted still passes the pty case and fails only the
  pipe twin. Four cover `check_ctrl_c_exit`, which is handed the raw byte on
  purpose so that a `0x83` counts as a high byte and not as a `^C`; it has four
  call sites, the same mistake could be made at any one of them, and none was
  covered.

  Before these, nothing that runs asserted any of it. The only tests pinning the
  masks were the four code-page cases in `tests/win_console.cc`, and by
  `todo.txt`'s account not one of them has ever reported anything on any
  machine.

  The suite goes from 86 checks to 102, none failing.

- **The checks were mutation-tested, and that is what shaped them.** A first
  round of five SECTRAN checks and five seven-bit cases left five real
  regressions undetected: SECTRAN clobbering A, dropping the cast that keeps
  DE+BC inside the 64K array, the BDOS 10 line editor not masking what it
  stores, and `check_ctrl_c_exit` fed the masked byte at BDOS 1 and again at
  BIOS CONIN. All five applied at once built warning-clean under
  `-Wall -Wextra` and the suite still reported 96 passed, 0 failed. The `W` and
  `A` tails, the line-editor case and three of the four `^C` cases exist because
  of that run; the same five-way mutant now fails six checks. Each check was
  then confirmed to fail for its own reason rather than for a neighbour's.

### Documentation

- **Whether a CP/M guest should see eight bits is settled: it sees seven.** The
  four `& 0x7F` console masks stay. No code changed for this; what changed is
  that the answer is written down with what it costs, and that something now
  tests it. README's Known Limitations carries the measurements: the byte that
  masks to zero is consumed rather than delivered, so `80 41` at a BDOS 6 guest
  yields `41` alone; two byte values do this, `0x00` and `0x80`, where real CP/M
  loses only the first; BIOS CONST and BDOS 6 contradict each other on a typed
  `0x80`, status saying ready and the read saying no character; and the mask is
  applied after every raw-byte test, so a raw `0x8D` is stored as CR rather than
  ending a line early and a raw `0xFF` is stored as `0x7F` rather than acting as
  rubout.

  The count in that section moves too. The item said four read sites; there are
  six — `bdos_aux_input` (BDOS 3) and `bios_reader` mask identically. Those two
  are the Reader device, they are documented, and they are still asserted by
  nothing.

- **`docs/cpm_disk_formats.md` gains a SECTRAN detail entry** in the same
  per-function list as SELDSK, the other HL-returning BIOS call, including that
  this emulator's own DPH sets XLT = 0 so a guest driving it through SELDSK
  takes the no-translation path.

- **README's BIOS section and `CPM_BIOS_DISK` row follow the code.** SECTRAN is
  out of the stub list and into a bullet of its own, "Of the seven" is now "Of
  the six", and the env-var table row names the six calls the modes still cover.
  Anyone who relies on `=error` will find the carve-out there as well as here.

- **`tests/README.md` describes the new cases** and gains a `sectran.asm` entry.
  The gate count moved from 35 to 42 in all five places it is written — the
  `run_tests.sh` comment and its `skipped=$((skipped + 42))`, `README.md`, and
  `tests/README.md` twice — of which only the second is the source. Keeping
  those in step is what the last bullet of the v4.7.1 entry below is about.

- **Stale `cpmemu.cc:NNNN` citations are now function names.** Five references
  naming four distinct lines — four in `src/os/linux/platform.cc` and one in
  `tests/win_console.cc` — had drifted onto a `get_reg16` call, a bare brace, a
  blank line and an unrelated `fprintf`. Function names cannot rot the same way,
  which is the point.

## [4.7.1] - 2026-09-01

Two bugs the v4.7.0 README audit turned up. Both were found by reading the
source in order to document it, neither had a test, and both predate the
changelog. `src/cpmemu.cc` moves by 27 lines added and 9 removed, most of that
a comment and a five-line helper; the tests are the point.

### Fixed

- **`--save-memory` wrote nothing when the program exited through BDOS 0,
  which is how most CP/M programs end.** Three things are a CP/M program
  finishing — BDOS 0 System Reset, BIOS WBOOT, and a jump to `0x0000` — and
  each called `exit(0)` from wherever it was noticed. Only the jump called
  `do_save_memory()` first. So the flag worked for a guest that ended with
  `jp 0` and silently produced no file for one that ended with `ld c,0` /
  `call 5`, with nothing on stderr either way. That is the case the flag exists
  for: MOVCPM and SYSGEN are the two programs named in its own help text and
  both exit through the BDOS. Measured before the fix, with a guest that writes
  `A5 5A` at `0200h`: `--save-memory` plus `jp 0` wrote the image, the same
  guest plus BDOS 0 wrote no file at all, and BIOS WBOOT wrote none either. The
  three paths now go through one `program_exit()` that prints, saves and exits.
  `--save-range` works from all three, which it could not before because two of
  them never reached the writer. A fourth exit turned up while this was being
  checked and is fixed with it: the nine-billion-instruction watchdog at the
  bottom of `main()` returned 0 without writing an image or saying it had not,
  which is the one place a post-mortem is worth most. The suite cannot reach
  that one - the limit is about eight minutes of running - so it is the only
  part of this release checked by reading rather than by running.
- **`CPM_BIOS_DISK=fail` was byte for byte identical to `CPM_BIOS_DISK=ok`.**
  Both branches ran `set_reg8(0x00, reg_A)`; only the debug line and the
  startup message differed, so the emulator announced "BIOS disk functions will
  return failure" and then handed the guest the success code. A guest could not
  tell the two modes apart, which made one of the three documented settings
  unreachable in practice. `fail` returns A = 1 now, the CP/M BIOS permanent
  error. Of the seven calls in that group only READ and WRITE return a status
  in A — HOME, SETTRK, SETSEC and SETDMA return nothing — so the byte is simply
  unread for the others, which is why the whole group can share one value.
  SECTRAN is the exception worth naming: it is documented to return the
  physical sector in HL, and this emulator sets only A and leaves HL as the
  guest left it. Measured with a guest that puts `DEAD` in HL and calls SECTRAN
  with BC = 0005 and DE = 0: HL comes back `DEAD` under both `ok` and `fail`,
  where a real BIOS answers 0005. (Under `error` the emulator exits inside the
  call, so the guest never gets HL back at all.) That is untouched here and is
  now an open item in
  `todo.txt` — it is a separate bug from either of these two, and A = 1 neither
  helps nor hurts it. `error` is unchanged and was always the only visible mode.

### Added

- **Nine checks, behind the existing assembler gate, and two guests to reach
  them.** `tests/savemem.asm` writes a marker and then finishes the way its
  command tail asks — `0`, `W` or `J` — so one guest covers all three exits;
  the suite runs it under `--save-memory --save-range=0200-0201` and compares
  the two bytes that come back, which a zero-length or truncated write would
  not survive. `tests/bios_disk.asm` calls HOME, READ or WRITE through the jump
  table and prints the status byte as hex, covering `ok`, `fail` for all three
  calls, and that `error` exits non-zero *with its diagnostic* — a bare
  non-zero exit is also what a failure to start looks like.

  Each check was then made to fail on purpose, which is the part worth
  recording, because the first draft of three of them could not. `savemem.asm`
  reached BDOS 0 with a `call`, so a build in which BDOS 0 no longer terminated
  the guest simply fell through into the WBOOT branch below it, saved the image
  there, and the check named for BDOS 0 printed PASS. The jump case had the
  same hole from the other side: `0000h` holds the `JP WBOOT` the emulator
  writes there, so an untrapped jump lands in WBOOT and saves anyway — and that
  one cannot be closed from inside the guest at all. The `call` is a `jp` now
  and every case greps stderr for the exit it is named after. Re-checked by
  building three mutants, each with one of the three paths removed: each fails
  exactly its own check and nothing else, where before two of them passed
  against a build with the path deleted outright. Reverting `fail` to A = 0
  fails its three checks and no others. The gate's skip count moves from 26
  to 35.

### Documentation

- `README.md` had documented both bugs as behaviour, since at the time they
  were. The `--save-memory` row no longer carries the BDOS 0 caveat, the
  `CPM_BIOS_DISK` row distinguishes the modes, and the BIOS list says which of
  the seven calls actually return a status. The ctrl+break paragraph 180 lines
  further down had its own copy of the old list and is fixed too - it now
  points at the option row rather than re-enumerating it, which is what let the
  two drift apart in the first place.
- The gate's check count is stated in four places and only one of them is the
  source. `README.md`, `tests/README.md` twice and the `run_tests.sh` comment
  all said 26; they say 35. `tests/README.md` also called the gated group "more
  than half the suite", which it was not at 26 and is not at 35 - it is about
  two fifths - and its list of sources assembled at test time had never gained
  `cli_tail.asm`, let alone the two added here. The comment that counted the
  assembled guests has had its number removed rather than corrected: it was
  wrong the last two times a guest was added.

## [4.7.0] - 2026-09-01

Everything below landed after the `v4.6.0` tag, which was published five months
earlier on 2026-03-29. This is the first release to carry a macOS archive; the
`.deb` and the `.rpm` are built as they were.

### Added

- **A macOS job in `.github/workflows/release.yml`.** `release.yml` built on
  `ubuntu-latest` and
  `ubuntu-24.04-arm` only, so there was no macOS download and nothing in CI
  ever compiled the platform layer's other half. `build-macos` is a job of its
  own rather than a third row in the matrix: every step in that matrix is
  Debian and RPM packaging — `apt-get`, `gem install fpm`, `fpm -t deb`, `fpm
  -t rpm` — and none of it has a macOS counterpart, so a matrix row would mean
  an `if:` on six steps plus a parallel set beside them. It builds the
  makefile targets first, because those are what someone building from source
  runs and their shared-library rules exist only on this platform, then one
  universal binary through cpack — `cpmemu-<version>-Darwin-arm64-x86_64.tar.gz`
  plus a versionless `cpmemu-macos-universal.tar.gz` so
  `/releases/latest/download/` URLs work, matching what the Linux job does for
  the `.deb` and the `.rpm`. The archive carries the binary, `libqkz80.a` and
  the headers and deliberately no dylib: a dylib's install name is an absolute
  path, so one shipped in a tarball the user unpacks wherever they like is a
  library dyld cannot find, and an `@rpath` layout is a bigger change than a
  release job. It was written by extracting every shell command from the YAML
  and running it by hand on macOS 27 arm64 — `lipo -info` reporting `x86_64
  arm64`, both slices running, the archive holding `bin/cpmemu`, seven headers
  and `libqkz80.a` — and then **the job ran for real on `macos-latest` in run
  33137416510 and succeeded**, alongside both existing Linux jobs. So the
  platform layer's other half is compiled in CI now, on a machine that is not
  the one this was written on.

- **Five Windows console cases, and the two things the harness needed to reach
  them — none of which has ever been executed.** `tests/win_console.cc` could
  not name a character above `U+00FF`: `inject_spec()`'s single-character branch
  went through `VkKeyScanA`, which takes a byte, and cast one byte to `WCHAR`.
  It can now, as `U+XXXX`, and `U+XXXX+YYYY` sends several back to back with
  nothing between them — which is the shape the `0xE0` bug below needs, since
  the harness otherwise sleeps between keys the way a person types. A case can
  also set the console input code page, which nothing in `tests/` had ever done
  even though the code page is what decides the bytes a character becomes, and
  can send a console control event, which is the only way to reach ctrl+break at
  all; the emulator is started in a process group of its own for that, or the
  event would come back and kill the harness. **Said plainly: there is no
  Windows machine and no wine here. All of this cross-compiles under
  `x86_64-w64-mingw32-g++` with no warnings, under `-Wextra` as well as the
  `-Wall` `run_tests.sh` requires, and not one line of it has run.** The five
  cases have never reported anything. That is in `todo.txt`.
- **`tests/8080/8080pre.com` runs in the default suite.** The preliminary test
  that ships with the exerciser: a fixed sequence rather than an exhaustive
  walk, printing `8080 Preliminary tests complete` and nothing else when it
  passes. It takes 0.09s against the exerciser's 3m21s beside it, so there was
  nothing to weigh up about `--zex`. `run_tests.sh`'s `check` takes emulator
  options now, which is what `--8080` needed.
- **8080 mode is tested, and `tests/8080/8080exm.com` is wired in.** `--8080` is a
  real feature and nothing tested it: zexdoc and zexall are thorough but they
  run the CPU as a Z80, so every rule that makes 8080 mode different — parity
  instead of overflow, the auxiliary carry, the fixed flag bits, no N flag —
  was reachable by no test at all. Two things close that. `tests/unit_8080.cc`
  links the CPU core directly and walks the input space where it is small
  enough to walk: 3.1 million ALU cases across the register, immediate and
  memory forms, 65536 per 16-bit increment, every value of the flag byte,
  checked against the documented 8080 rules written out in the test rather than
  against a recording of this emulator. It runs in under a second and is part
  of the default `run_tests.sh`; `make -C src unit` runs it alone. And
  `tests/8080/8080exm.com` — Ian Bartholomew's 8080 conversion of the same
  exerciser, in the tree and referenced by nothing since the first commit — now
  runs under `--zex` with `--8080`. It was right and the emulator was wrong: 19 of its 25
  groups mismatched, and both causes are fixed below. All 25 pass now.
- **The ADM-3A to ANSI output translator is tested.** Every other expected
  string in the suite is plain ASCII, so nothing anywhere put a byte into
  `console_output()` that changed `term_state`: the four-state escape parser,
  `ESC =` cursor addressing and the Kaypro `ESC G` attribute byte were covered
  by nothing. `tests/adm3a.asm` sends one of each, plus the control codes and
  an unknown escape, and the expectation is the exact ANSI byte string.
- **A suspend and a resume are tested, and so is a background start.** The two
  new cases at the end of `tests/pty_console.cc` build a session and a stand-in
  shell of their own, because a shell is what makes the bug below visible and
  the rest of that harness is deliberately not one. Worth knowing if you extend
  them: a child in an orphaned process group has `SIGTSTP` discarded rather than
  delivered, so the simpler setup cannot stage a stop at all — an earlier draft
  reported "SIGTSTP did not stop the emulator" and was measuring its own
  scaffolding.
- **The Windows console is tested on a real console.** `tests/win_console.cc`
  starts the emulator with stdin bound to the console it is attached to, writes
  the `INPUT_RECORD`s a keyboard produces with `WriteConsoleInput`, and compares
  the bytes the CP/M guest received — twenty cases over seven hand-assembled
  guest programs when it was written, each printing what it was handed as hex,
  so a failure names the wrong byte instead of describing a missing behaviour.
  Twenty-five now: the five in the bullet above were added later in this same
  cycle and have never run anywhere. Sixteen of the original
  twenty passed against the pre-change binary, which settled the open question
  about the WordStar diamond table: the scan codes for Ctrl+Up and Ctrl+Down had
  never been observed by anyone here, and they are correct. Four failed and are
  fixed below. `tests/win_console.bat` builds and runs it; `run_tests.sh` runs
  it on Windows and skips elsewhere.
- **The POSIX terminal is tested through a real pty.** `tests/pty_console.cc` is
  the counterpart, running the same guest programs through `tests/con_guests.h`
  so a case named the same on both platforms can be read side by side. The
  terminal layer had been reachable by no test at all — `enable_raw_mode()`
  returns immediately when stdin is not a tty, so every test in the suite ran
  with the whole layer switched off and a clean compile was the only evidence
  there was. The harness was validated against four deliberately broken
  emulators, each caught by exactly the cases that should notice.
- **The Windows build is cross-compiled by the test suite.** `run_tests.sh`
  cross-compiles the Windows half into a temporary directory whenever
  `x86_64-w64-mingw32-g++` is on PATH, and fails on a warning as well as an
  error. No Linux build and no CI job touches that code, so a change breaking
  only that side used to sit undetected until someone built on Windows.
- **`drive_A` through `drive_P` back a CP/M drive letter with a host
  directory.** The FCB drive byte was read and discarded, so `B:FOO.TXT`
  resolved against the working directory and would open A's copy if one was
  there. A configured drive is now confined to its directory, so a miss fails
  rather than falling through to something unrelated — the failure that reads to
  the guest as success. An unconfigured drive resolves exactly as before,
  verified byte for byte against the previous binary. BDOS 22 Make never went
  through the resolver at all, so a guest that made `B:FOO.TXT` and then opened
  it got two different files; Search First now scans the drive's directory; BDOS
  24 reports A plus every configured or selected drive; BIOS SELDSK accepts
  every letter, so the BIOS and the BDOS no longer disagree.
- **Ctrl+Up and Ctrl+Down** join the Windows extended-key table as `^W` and `^Z`,
  the WordStar scroll commands, beside the Ctrl+Left and Ctrl+Right already
  there. They previously missed the lookup, came back as a synthesized 0 and
  were swallowed with no sign to the user.
- `QKZ80_NO_TRACE` compiles the CPU core's trace calls out. Tracing is still
  compiled in by default; embedders that never call `set_trace()` were paying a
  virtual call at every traced event. The three downstream ports picked it up on
  their next build without being told.
- `--ctrl-c-exit` / `--no-ctrl-c-exit` and a `ctrl_c_exit` config directive.
- `-Wextra` is on in `src/makefile`, and `-Wshorten-64-to-32` where the
  compiler has it (see Fixed, below).

### Fixed

- **A guest polling BDOS 6 against redirected input hung forever on POSIX.**
  `stdin_has_data()` in `src/os/linux/platform.cc` returned false outright for
  anything that was not a tty, on purpose, so BDOS 6, BDOS 11 and BIOS CONST
  never saw a pipe or a file. The consequence was not "batch runs are quieter":
  the read in `cpmemu.cc` was unreachable, `note_console_eof()` never counted,
  and the 1024-read give-up that ends such a run on Windows could not fire.
  Measured with the repo's own `con6hex` guest from `tests/con_guests.h`:
  `cpmemu con6hex.com < in.txt` and `printf 'AB.' | cpmemu con6hex.com` both ran
  until they were killed and printed not one byte of their own input; the same
  input through blocking BDOS 1 printed `41 42 2E` and exited at once. POSIX
  matches Windows now — `os/windows/platform.cc` has always answered for a pipe
  through `PeekNamedPipe` and for a file from its own position — and the two
  platforms no longer disagree about whether a guest that polls as a break
  check can take a byte of its own script. Both cases now print `41 42 2E` and
  exit 0 in 0.07s, and `< /dev/null` reaches
  `[Exiting: 1024 console reads past end of input]`, which nothing on POSIX
  could reach before. `select()` rather than `poll()`, and that was measured
  rather than chosen: on macOS 27 `poll()` sets `POLLNVAL` on `/dev/null` and
  `/dev/zero`, descriptors `fstat()` is perfectly happy with, so a `poll()`
  implementation would have reported "nothing waiting, ever" and hung exactly
  where this change is meant to stop hanging. `EINTR` is retried rather than
  read as "no character", since `SIGCONT` and `SIGWINCH` arrive here in
  ordinary use. Three `tests/pty_console.cc` cases cover it: the two that
  pinned the old behaviour used a *bounded* poller and so never hung, and were
  replaced with the same guest, input and expected bytes as the Windows case
  "polled input arrives from a file, not only from a pipe" so the two suites
  can be read side by side; a third, "a polled reader that runs out of input is
  stopped", covers the give-up path.
- **`make shared` on macOS wrote a Mach-O called `libqkz80.so`, with a bare
  install name, and a consumer that linked cleanly aborted at exec.** Not a
  cosmetic mismatch: Apple's linker does search for a `.so` and prefers it over
  the `libqkz80.a` sitting beside it in the same `-L` directory — traced with
  `-Wl,-t` — and the install name inside it was the bare string `libqkz80.so`,
  which dyld resolves only from the build directory it happened to be run in.
  So it looked fine where it was built and died everywhere else:
  `dyld: Library not loaded: libqkz80.so`, exit 134. It is
  `libqkz80.4.dylib` now with an unversioned `libqkz80.dylib` symlink beside
  it, laid out as every other dylib on the system is; `-install_name` is an
  absolute path, `-compatibility_version` is the major and
  `-current_version` the full version, and `-headerpad_max_install_names`
  leaves `install_name_tool` room. `make install-lib` re-stamps the install
  name for wherever `PREFIX` actually puts it, because the link happens before
  a `PREFIX` given only on the install command line is known. Measured: a
  consumer built from a different working directory against an installed
  prefix records that prefix and runs; installing the same build tree into two
  prefixes in a row gives each its own install name and its own `libdir`;
  `codesign -v` stays happy across the re-stamp; `make uninstall-lib` removes
  the symlink too. `make clean` removes `*.dylib`, which it did not. Linux is
  untouched — `make -n UNAME_S=Linux libs` still emits `c++ -shared -o
  libqkz80.so` verbatim, which is the only check the Linux half of any of this
  has had.
- **`make STATIC=1` on macOS produced a link error rather than a static
  binary, and is now refused rather than attempted.** The SDK ships no
  `crt0.o`, no `libc.a`, no `libSystem.a` and no `libc++.a`, so `-static`
  stopped at `ld: library 'crt0.o' not found` — measured on macOS 27 arm64 with
  Apple clang 21. Quietly dropping the flag would have been worse than
  failing, because `-static-libstdc++` *is* accepted and silently ignored by
  the same compiler, so whoever asked for `STATIC=1` would have got a
  dynamically linked binary they believed was static and found out from a
  user's machine. `src/makefile` stops with a `$(error)` naming
  `MACOSX_DEPLOYMENT_TARGET` as the thing that actually controls how old a
  macOS the binary will run on — measured rather than guessed:
  `make MACOSX_DEPLOYMENT_TARGET=12.0` gives `LC_BUILD_VERSION` `minos 12.0`
  against `minos 27.0` without it. It fires at parse time, so `make clean
  STATIC=1` stops as well; `release.yml`'s Linux job is the only caller and
  does not pass it on Darwin. `-static` on Linux is unchanged.
- **`qkz80.pc` named directories the install does not use, and produced a
  static link that could not work.** `libdir` and `includedir` were hardcoded
  as `${prefix}/lib` and `${prefix}/include/qkz80`, so they were wrong the
  moment `LIBDIR` or `INCLUDEDIR` moved; they come from the same variables the
  install uses now. There was no `Libs.private` at all, so `pkg-config --static
  --libs qkz80` handed a C driver a link with no C++ runtime under it —
  measured, `cc main.o shim.o libqkz80.a` failed on `vtable for
  __cxxabiv1::__class_type_info`, `operator new`/`delete` and
  `___gxx_personality_v0`. It is `-lc++` on Darwin and `-lstdc++` on Linux
  (`make -n UNAME_S=Linux`), only `--static` reads it, and the same C driver
  links and prints its answer now. The rule was also depending on
  `qkz80.pc.in` alone, so `make install-lib PREFIX=A` followed by `PREFIX=B`
  installed a stale `.pc` still pointing at A; it is `.PHONY` and regenerates.
  The version is no longer a third hand-maintained copy either — `qkz80.pc.in`
  takes `@VERSION@` from `LIB_VERSION` in the makefile. `src/CMakeLists.txt`
  still carries its own in `project(... VERSION ...)`; the makefile comment
  says so.
- **The pty suspend/resume case failed on Darwin, and it was the harness that
  was wrong.** "a suspend puts the terminal back, and a resume takes it again"
  reported "the terminal was not put back on exit" on every run — four out of
  four, three against the committed binary and one against a fresh build, so
  neither flaky nor stale. The emulator was fine: the suspend, the resume, the
  raw re-apply and the `41 42 2E` all passed and only the exit-time check
  failed. Darwin revokes a pty slave for every other descriptor the moment the
  session leader exits, and the stand-in shell these two cases build *is* the
  session leader, so by the time `run_suspend_case()` looked at the fd there
  was nothing there — instrumented, `tcgetattr` returned `-1`/`ENOTTY` and
  `isatty()` `0`, meaning the check could only ever have said "not put back"
  whatever the emulator did. The shell reads the terminal itself now, the
  moment `waitpid()` reports the emulator gone, and reports
  `PUTBACK`/`STRANDED`/`NOTTY` down the note pipe it already had. This is
  strictly tighter than what it replaced, on Linux too: it looks between the
  emulator's exit and the shell's own exit rather than after both, and nothing
  is skipped on any platform. Not vacuous — against a deliberately broken
  emulator with `atexit(disable_raw_mode)` commented out it fails, with 15 of
  33 cases failing in total. `tests/run_tests.sh` is 76 passed, 0 failed, 5
  skipped on this Mac, where it was 74 passed, 1 failed before.

- **`-Wshorten-64-to-32` stopped every GCC build**, `release.yml`'s
  `ubuntu-latest` and `ubuntu-24.04-arm` jobs included. It is a Clang-only
  option and GCC does not ignore an unknown `-W` flag, it fails the compile, so
  the build died on the first object file. `src/makefile` probes for it now and
  adds it only where it exists. Release-blocking: the flag and the breakage
  arrived in the same unreleased change, so nothing released carries it and
  nothing released would have built either.
- **A signal could leave a POSIX terminal raw for good, and nothing would put it
  back.** This is what a loaded run actually turned up while chasing the
  intermittent `tests/pty_console.cc` kill-case failures in `todo.txt` — an
  emulator bug, not a harness one, and not the mechanism that entry suspected.
  `apply_raw_mode()` sets `raw_active` *after* its `tcsetattr` returns, while
  the settings are live in the kernel from the moment the call completes there —
  and the restore was gated on that flag. A signal delivered in the gap
  found `raw_active` false, skipped the restore, and left the user's shell with
  no echo. The gap is a few instructions wide, which makes it rare rather than
  impossible: reproduced once in 120 runs of the seven kill cases in
  `tests/pty_console.cc` with 64 spinning processes on a 2-core box, on the
  `SIGQUIT` case, reported as "the terminal was not put back on exit". Widening
  the gap to 50ms on purpose makes it all seven, every time; with the restore no
  longer consulting `raw_active` it is all seven passing with the 50ms still
  there. `termios_saved` is the guard instead — it means "there is a terminal to
  put back", which is the question actually being asked, and restoring one that
  was never made raw writes back the settings already on it.
- **The Windows console took a character for a special key prefix.**
  `read_one_key()` read one byte at a time through `_getch()` and treated `0x00`
  and `0xE0` as the prefix of a two-byte special key, with `!_kbhit()` as the
  tie-breaker. `0xE0` is also an ordinary character: in code page 437 it is
  alpha, and in 65001 it leads every character from `U+0800` to `U+FFFF`.
  Measured on a real console before the change and recorded in `todo.txt`, code
  page 437: alpha alone reached the guest as `60` after the usual 7-bit mask,
  but alpha immediately followed by `A` gave
  `E0 41`, the `41` was eaten as a scan code, no table entry matched it, and the
  guest got **neither** character. The input path reads `INPUT_RECORD`s with
  `ReadConsoleInputW` now, which removes the guess rather than narrowing it, and
  with it come the five changes it forces: only key presses are looked at, a
  `wRepeatCount` above 1 is replayed a press at a time rather than expanded, the
  `WCHAR` is encoded in the console input code page (so a surrogate pair, which
  arrives as two records, becomes one character), `extended_keys[]` is keyed on
  the virtual key code plus a ctrl flag instead of CRT scan codes, and the
  two-slot queue is eight. Every key the table already handled is unchanged,
  Ctrl+Left/Right and the Ctrl+Up/Ctrl+Down added at 0b8dc2b included. One thing
  the key-press filter would otherwise have lost is kept deliberately: alt plus
  a numeric keypad code point is delivered by the console on the *alt release*,
  and that release is let through when it carries a character. **Cross-compiles
  clean; never executed.**
- **ctrl+break left the Windows console in raw mode**, and there was no
  `SetConsoleCtrlHandler` anywhere in `src/`. Clearing `ENABLE_PROCESSED_INPUT`
  keeps `^C` away from the handler — it becomes an ordinary `03` for the guest,
  which is what WordStar wants — but ctrl+break is not gated on that bit, and
  neither is the console window closing, a logoff or a shutdown. The default
  handler ends the process without running `atexit`, so `disable_raw_mode()`
  never ran: measured, the child exited `0xC000013A` and the console mode stayed
  at `0x1A0` instead of returning to `0x1F7`, leaving the shell with no echo.
  There is a handler now, on the same five events, and it returns `FALSE` so the
  process still dies of what it was sent and the exit code a caller sees is
  unchanged — the same reason the POSIX handler re-raises with the default
  disposition rather than exiting tidily. **Cross-compiles clean; never
  executed.**
- **The pty console harness gave one timeout budget to two different waits.**
  `todo.txt` recorded this as the suspect behind the intermittent kill-case
  failures and flagged it as a guess rather than a measurement. It is real, and
  it is one of the two mechanisms — the other being the `raw_active` race above,
  which is the one a loaded run here reproduced. `run_case()` spun until
  `tcgetattr` showed `ICANON` clear and then waited for the child to exit, both
  against the same 10s measured from one `start`, so a slow start ate the wait
  and the case reported a hang that never happened. Confirmed by making
  the start slow on purpose rather than waiting for a loaded machine to do it:
  with a wrapper that sleeps before it execs the emulator, and the emulator
  itself untouched and healthy, six of the seven kill cases went 6 pass at 0s and
  at 5s, 3 pass 3 fail at 9s, and 2 pass 4 fail at 9.9s and 9.95s, every failure
  reading "the emulator had to be killed: it never finished". The exit wait has a
  budget of its own now, and all six pass at every one of those delays. Which six
  is not recorded: the file holds seven - one plain kill and six signals - and the
  run above reported six. How much the
  exit needs is not uniform either, which is the other half of why one budget was
  tight: four of the seven signals dump core, so the reap waits on whatever the
  host does with one — measured here, unloaded, with `core_pattern` piping to
  apport, `SIGQUIT` 445ms, `SIGSEGV` 1385ms, `SIGBUS` 1327ms and `SIGABRT`
  1392ms, against `SIGTERM` 11ms, `SIGHUP` 3ms and `SIGINT` 3ms. Separating the
  budgets uncovers a way for a signal case to pass having proved nothing — never
  reach raw mode, and the terminal it compares is the one it started with — so a
  signal case is now held to having been observed in raw mode, and says so when
  it was not.
- **`cpack` named every non-Windows archive with no architecture.**
  `src/CMakeLists.txt` never set `CPACK_PACKAGE_FILE_NAME`, so the default
  `name-version-system` applied and a linux amd64 build and a linux arm64 build
  were both `cpmemu-4.6.0-Linux.tar.gz`: two different binaries under one
  filename, so whichever is attached to a release second replaces the first and
  someone downloads a binary that cannot run. Verified with `cpack` here — the
  same tree produced `cpmemu-4.6.0-Linux.tar.gz` before and
  `cpmemu-4.6.0-Linux-x86_64.tar.gz` after, and a toolchain file naming
  `aarch64` gives `cpmemu-4.6.0-Linux-aarch64`, which was read out of
  `CPackConfig.cmake` rather than built. Nothing in CI publishes a cpack archive
  today, so this breaks nothing and stops being a trap for whoever adds a job
  that does. The rest of the macOS release path — `STATIC=1`, the shared
  library, the install name and a job to build any of it — is fixed above,
  later in the same cycle.
- **`DAA` in 8080 mode always subtracted.** It read bit 1 of the flag register
  as the Z80's N flag, and 8080 mode forces that bit to 1 because that is what
  an 8080's flag register reads back — so every `DAA` under `--8080` took the
  subtract path. `DAA` on `1Ah` gave `14h` where an 8080 gives `20h`; on `9Ch`
  it gave `36h` where an 8080 gives `02h` with carry. That is every BCD program
  under `--8080`, not an edge case, and it is in `v4.6.0` and every tag before
  it. Z80
  mode is untouched by this and by the fix below — both are gated on the mode,
  no public signature changed, and zexdoc and zexall still report 67 groups each
  with no mismatches, which matters because three other emulators compile
  `src/qkz80*` directly out of this tree.
- **`CMA`, `STC` and `CMC` wrote the Z80's half carry in 8080 mode.** On the
  8080 `CMA` affects no condition bit and `STC` and `CMC` affect only the carry;
  the bit the Z80 rules were writing there is the 8080's auxiliary carry, which
  a following `DAA` reads. This is why 19 of `8080EXM`'s 25 groups mismatched
  rather than the two that name `DAA` and the rotates: the exerciser's own
  harness runs an `STC` after every test instruction, to put back the carry it
  clobbered reading the stack pointer, and that `STC` was clearing the auxiliary
  carry the instruction under test had just produced. A wrong `STC` corrupted
  the recorded state of almost every group, `MOV` and `MVI` included, which set
  no flags at all.
- **Suspend and resume left the emulator on a cooked terminal for the rest of
  its life.** `enable_raw_mode()` ran once, at startup, and nothing re-applied
  it, while bash and zsh write their own termios back when they take a job into
  the foreground. Measured against a real interactive bash: `kill -TSTP`, then
  `fg`, and the guest received none of what was typed at it — the line
  discipline echoed `B.` back to the shell instead, and the emulator had to be
  killed. There is a `SIGTSTP` handler now that puts the terminal back before
  the process stops, and a `SIGCONT` handler that takes it again; after the fix
  the same script gets `42 2E` and a clean exit. Of the two, the resume is the
  one a bash user sees — bash and zsh write their own termios over the stopped
  job's terminal anyway, so they mask the first half — but a terminal handed
  back raw is still the emulator's own bug wherever the parent is not a
  job-control shell, and `tests/pty_console.cc` asserts it directly rather than
  through what a shell happens to paper over. The unblock in the `SIGTSTP`
  handler is not decoration: `signal()` gives BSD semantics, which block the
  signal for the duration of its own handler, so a bare `raise()` there only
  marks it pending and the emulator keeps running. `SIGCONT` is handled
  separately rather than folded in, because `SIGSTOP` cannot be caught at all
  and `SIGTTIN`/`SIGTTOU` stop the process without going near `SIGTSTP` — that
  last one is `cpmemu prog.com &` followed by `fg`, where the `tcsetattr` in
  `enable_raw_mode()` runs in a background process group. On Linux that
  interrupted `ioctl` is restarted after the `fg` and completes with no handler
  involved, so the handler is what a platform returning `EINTR` needs. One thing
  it cannot fix, said plainly: a shell that writes the terminal *after* sending
  `SIGCONT` is racing the handler, and nothing here can win that race. bash and
  zsh hand the terminal over first.
- **The status calls lied about buffered input.** `stdin_has_data()` selected on
  the raw fd while `console_getchar()` went through `getchar()`; a single
  `read(2)` pulls a whole burst into stdio's buffer, `select()` cannot see past
  the first byte, and BDOS 6, BDOS 11 and BIOS CONST then all reported "no
  character" with the rest of the input sitting in that buffer. Reproduced on a
  pty three runs out of three. Since a POSIX arrow key is `ESC [ A`, a program
  polling BDOS 6 took the ESC and stalled with `[A` stuck in the buffer — the
  POSIX counterpart of the Windows arrow-key bug. Fixed by deleting the second
  buffer rather than keeping two in step. The same split existed on the Windows
  pipe path and is fixed the same way.
- **Five ^C killed the emulator with no way to turn it off**, and WordStar binds
  ^C to page-down, so five page-downs lost the unsaved document. The exit is
  switchable now, and the five have to land within two seconds of the first.
- **A reader looped forever on exhausted input.** BDOS 1 turned every read past
  the end of redirected input into CR, so a program that keeps reading emitted
  carriage returns until something killed it. The first read past the end still
  answers CR; later ones answer `^Z`, which is what BIOS CONIN here has always
  returned — the two calls disagreed. A guest that checks for neither is stopped
  after 1024 consecutive reads past the end.
- **BDOS 6 spun at end of input** for the same reason from the other side:
  `bdos_direct_console_io` turned the -1 into 0, which is also its value for
  "nothing waiting yet", so the give-up counter neither incremented nor reset. It
  routes through the shared `note_console_eof()` now and exits in 0.00s where
  the pre-fix binary had to be killed after 15 seconds. This closed the tty and
  Windows cases only; the POSIX redirected cases could not reach the read at
  all until `stdin_has_data()` was changed, above, later in the same cycle.
- **BDOS 10 silently dropped about twenty control characters**, TAB and ESC
  included, so ESC-to-cancel never reached the guest. It consumes only what
  CP/M 2.2 RDBUF consumes, stores the rest, and implements `^R`, `^E`, `^X` and
  `^P`.
- **POSIX raw mode clears IEXTEN**, so BSD and XNU stop eating VLNEXT (`^V`) and
  VDISCARD (`^O`) — they are gated on IEXTEN alone, outside the ICANON block, so
  the macOS build was losing both. Measured on macOS 27 arm64: with the clear,
  every byte `0x01`–`0x1F` and `0x7F` reaches the guest; without it, `^O` and
  `^V` vanish and nothing else changes. The Linux-only reader is told so by the
  test itself, which reports what the clear was worth on the machine it ran on.
- **Windows clears `ENABLE_QUICK_EDIT_MODE`**, so a stray mouse click no longer
  starts a selection that freezes guest input and shadows `^C`.
- **A file of 2^31 records or more came back empty.** `write_dir_entry` computed
  `int records = (file_size + 127) / 128` from an `int64_t`; past 274877906817
  bytes — reachable on any LP64 host, cheap with a sparse file — `records` goes
  negative, the clamp never fires, and the RC byte and the whole allocation map
  come back zero, so the guest sees a 256 GiB file as empty. `bdos_file_size`
  had the same shape and now saturates rather than wrapping to a small number
  that looks legitimate.
- **Emulator options written after the program name were handed to the guest.**
  `cpmemu prog.cfg --no-ctrl-c-exit` left the exit on and said nothing. Both
  passes now share one definition of the option chain, and recognised options
  are removed from the command tail rather than duplicated into it.
- **A mistyped config key is reported instead of absorbed.** Anything the parser
  does not recognise becomes a file mapping, so `verbsoe = 1` registered a
  mapping for a CP/M file named VERBSOE and said nothing. It still does that —
  a bare word is a legal CP/M name — but no longer in silence. Two deliberately
  narrow checks, mutually exclusive so a line warns once, and every config in
  `examples/` was checked for false positives.
- **The two dead file-mapping forms work.** `*.BAS = /dir/*.bas` used the host
  side literally and opened nothing; a `*` there now takes the text the CP/M
  pattern matched. `*.BAS = text` registered "text" as a path; a value that is
  only a mode is a mode rule now, applied to whatever the later steps resolve,
  so it composes with drive directories rather than competing with them.
- **`run_tests.sh` had never run in any form** — CRLF line endings killed it at
  parse time, and underneath that it invoked a binary no build file in the repo
  produces. Rewritten rather than repaired: eleven defects in all, the root one
  being a `2>&1` that forced a `grep -v` filter which deleted test 1's output
  outright. `make_test.sh`, `test_emulator.sh` and `test_ixh_debug.sh` had the
  same faults and are fixed the same way.

### Removed

- **Two byte-identical copies of the 8080 exerciser.** It was in the tree three
  times over and only one copy was run. `tests/8080/` is the canonical one: a
  verbatim copy of superzazu's `cpu_tests`, each `.com` beside the `.mac` it was
  assembled from and a `.prn` listing, with a README naming where they came
  from. `tests/8080EXM.COM`, which `--zex` used to run, was byte for byte
  `tests/8080/8080exm.com`; `tests/8080exer.com` was byte for byte
  `tests/8080/8080exer.com` and was run by nothing. Both are gone and `--zex`
  runs the copy in `tests/8080/` — 25 groups, no CRC mismatches, run at the new
  path to check the move, in 3m21s on a machine slower than the one the 3m41s in
  `tests/README.md` came from. `tests/8080/8080exer.com` stays and is still run by nothing,
  which is a decision rather than an oversight: it is the same 25 groups as
  `8080exm` and takes the same minutes, and where `8080exm` prints the CRC it
  computed, `8080exer` prints `OK`, so a failing group tells you less and a
  passing run tells you nothing `8080exm` did not. Deleting it would leave its
  `.mac` and `.prn` describing a program that is not there. `tests/README.md`
  says all of this.
- **Fifteen compiled test binaries, and fifteen dead sources — not quite the
  same set.** The binaries were build output committed into `tests/`, two of
  them (`test_8080_baseline`, `test_commit_4c7bd4d`) with no source in the tree
  at all, and two of the sources had no binary. Nothing built or ran any of it:
  no make target, no `run_tests.sh` line. The sources had rotted past compiling
  — `qkz80` has taken a memory object in its constructor for a long time and
  `get_mem()` returns `qkz80_uint8*`, so all fifteen fail on their first two
  lines — and every one of them printed its result and returned 0 whatever the
  CPU did, so wiring them in as they stood would have added fifteen tests that
  could not fail. `tests/unit_8080.cc` covers what they were reaching for, with
  assertions and an exit status.
  `.gitignore` now names the binaries the current tests build — `unit_8080`,
  `pty_console`, `win_console` — so those cannot be committed by accident.

### Documentation

- **`README.md` was audited section by section against the source and rewritten
  where the two disagreed — 485 lines to 796.** Five months of changes had gone
  in without it, and the audit found more than the missing features: the memory
  map reserved `0xFC00` for a CCP that does not exist and gave the TPA an end
  address a page below where the loader actually stops, the first line of the
  file promised "comprehensive BDOS/BIOS support" over a BIOS whose disk calls
  are stubs, the BDOS table called three acknowledged no-ops (BDOS 28, 29, 30)
  Supported and stopped at 40 when 48 is implemented, the BIOS list predated
  SELDSK answering for every drive letter, the ^C hatch claimed "there is no
  other way out" where Windows ctrl+break is one, and the sample config's
  `*.BAS = ${HOME}/basic text` line names a directory on the host side — a form
  that opens and then reads EOF forever. Newly documented rather than newly
  corrected: `drive_A`..`drive_P`, the ADM-3A to ANSI translator with its
  sequence table (it was in the emulator from the start and in the README
  never), the qkz80 library and its `pkg-config` entry, suspend and signal
  handling, that console input is masked to seven bits, and that `--save-memory`
  writes nothing when the guest exits through BDOS 0 — which is how most CP/M
  programs end. Every claim added or changed was checked against the source and,
  where it could be, run: the library consumer example compiles under
  `-Wall -Wextra` and runs, `-DQKZ80_NO_TRACE` takes `qkz80.o`'s `.text` from
  26,046 bytes to 11,390, and the seven-bit measurement `43 29 4E 31 41 2E` came
  from piping the UTF-8 for e-acute, alpha, `A` and `.` at a hex-echo guest.
- **macOS is documented as a platform you can install and build on.** `README.md`
  had no macOS install section at all, and now names the universal archive, the
  `xattr -dr com.apple.quarantine` line and — this is the part worth writing
  down — what happens when you skip it. The binary is signed ad hoc and is not
  notarized, so Gatekeeper refuses it, and from a terminal that refusal has no
  visible form: measured on macOS 27, the process starts, prints nothing and
  sits in state `SN` until it is killed, where the same binary with the
  attribute removed runs immediately. `curl -L` tags the download and macOS
  `tar` copies the tag onto every file it extracts, so it lands on `bin/cpmemu`
  as well as on the archive. `docs/BUILDING.md` gains the makefile and CMake
  routes: why `STATIC=1` is refused and what to use instead, what `make shared`
  produces and why it is not a `.so`, and the universal-binary cpack
  invocation. Notarizing properly needs a Developer ID certificate and
  `notarytool`; that is open in `todo.txt`. (It is not, as of v4.8.0:
  `notarytool` is written and gated, the certificate step is in
  `MANUAL_CHECKS.md`, and `todo.txt` is empty. Left as written otherwise —
  this is what the release said at the time.)
- **`todo.txt` is open items only again, and the checks that need a person are
  a file of their own.** It had grown into an account of work already finished
  — three of its six entries opened or closed with a paragraph explaining what
  had landed and pointing at this file — and roughly two lines in three asked
  nobody to do anything. It is 86 lines down to 46, every surviving item tagged
  with what a machine has to be to pick it up (`[MAC]`, `[WINDOWS]`,
  `[DECISION]`, `[RELEASE]`), and the four-terminal keyboard pass moved to a
  new `MANUAL_CHECKS.md` as a checklist with the expected bytes in it. Two
  numbers in it were wrong and had been copied out of source comments rather
  than measured: the byte string the guest gets after the `& 0x7F` (see below),
  and a claim that two POSIX cases and a Windows one ran "the same guest" —
  they ran different guests with different expectations, and that error was
  duplicated in `tests/pty_console.cc`, where the comment has been rewritten
  with the cases it describes.
- **The masked-byte measurement in `src/os/linux/platform.cc` was arithmetically
  impossible.** The comment recorded the guest receiving `C3 29 4E 31 42 23 62
  00 14`, but `0xC3 & 0x7F` is `0x43` and no byte at or above `0x80` survives
  the mask at all. Re-measured with `con1hex` against the UTF-8 for e-acute,
  alpha, pound and em-dash: `43 29 4E 31 42 23 62 00 14`. The `ISTRIP` entry
  further down this section quoted the same wrong string out of that comment
  and is corrected too.
- **`src/CMakeLists.txt` no longer says "there is no Mac here".** The comment
  on the cpack archive-naming branch said it was written from the documentation
  and never measured. It is measured now: a plain build names the archive
  `cpmemu-4.6.0-Darwin-arm64.tar.gz` and
  `-DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"` names it
  `cpmemu-4.6.0-Darwin-arm64-x86_64.tar.gz`, with `lipo -info` confirming both
  slices.

- **The `ISTRIP` comment and the four `& 0x7F` read sites contradicted each
  other, and now they do not.** The comment in `src/os/linux/platform.cc` said
  the 8th bit survives and that clearing `ISTRIP` "is all we need". The first
  half is true and measured — 128 of 128 high bytes reach `read()` unchanged —
  but the second half is not: `cpmemu.cc:1591` (BDOS 1), `:1771` (BDOS 10 buffer
  store), `:2361` (BDOS 6) and `:2799` (BIOS CONIN) all mask with `& 0x7F`, so a
  high byte arrives at the guest with its top bit gone. The comment now says
  what the clear does — keeps the bit through the line discipline — names the
  four sites that then take it off, and records what the guest actually gets:
  the UTF-8 bytes for e-acute, alpha, pound and em-dash come out as
  `43 29 4E 31 42 23 62 00 14`, and on the polled path a byte that masks to
  `0x00` is dropped entirely because BDOS 6 reads 0 as "no character". **Only
  the prose changed. Whether CP/M should see eight bits is a real decision and
  nothing here makes it**; it is stated in `todo.txt` for whoever does.
- **README records that three other emulators compile `src/qkz80*` out of this
  working tree.** Related Projects listed them; what it did not say is that they
  do not depend on a cpmemu *release*, so an edit to `qkz80.cc` lands in all
  three on their next build with no notification. The mechanisms differ and the
  new section says which is which: ioscpm has 11 symlinks in `iOSCPM/Core/`
  pointing at `../cpmemu/src/qkz80*` and builds them as Objective-C++ for iOS at
  `c++17`/`gnu++20`; z80cpmw's `.vcxproj` compiles
  `$(SolutionDir)..\cpmemu\src\qkz80*` in place under MSVC at `/W3`;
  romwbw_emu's `src/makefile` falls back to `../../cpmemu/src` when pkg-config
  has no `qkz80` entry. Only romwbw_emu has a version gate and only in CI, where
  `release.yml` and `test.yml` check out a pinned `CPMEMU_REF` — `9a94e8d` as
  this is written. `todo.txt` had recorded that clone as unpinned; it is not any
  more, and the entry it came from is closed. 06262ff is the worked example of
  the mechanism running quietly in the good direction: it added
  `QKZ80_NO_TRACE` and all three picked it up without being told.
- **A full `zexdoc`/`zexall` run is recorded: 67 instruction groups each, zero
  CRC mismatches, 13m46s for the pair.** `tests/README.md` had said both suites
  "show CRC mismatches on all tests" and listed the instruction groups it blamed.
  Nothing could tell a finished run from a truncated one, because the old runner
  capped the suites at 180 seconds — about five groups in — and printed the
  partial output as the result. The exercisers are opt-in behind `--zex` now,
  and a run that stops early cannot read as success.
- **The example configs documented three features that do not exist**:
  `drive_A`/`drive_B`/`drive_C` were not directives and fell through to the
  generic mapping branch, a wildcard on the Unix side did nothing, and a
  mode-only mapping did nothing. Three of the seven configs were built entirely
  around the first. All seven are rewritten against what the parser actually
  does, and `examples/README.md` is rebuilt around a table of the real
  directives — nine at the time of that rewrite, ten once `drive_A`…`drive_P`
  became real (see Added, above) — with the dead forms listed explicitly so
  nobody reintroduces them.
- README corrections: Z80 is the default CPU mode, not 8080; `--save-memory`,
  `--save-range`, `--int-cycles`, `--int-rst` and `CPM_DEBUG` were undocumented;
  BDOS 10 is supported, not a stub. The MSIX download link 404s — only v4.5.0
  and v4.5.1 ever had one — and now points at the asset that exists.
- Ctrl+V on Windows Terminal is documented as a known limitation: the binding
  does not fall through and no `SetConsoleMode` call changes it.

## [4.6.0] and earlier

Not written up here. See `git log` — the commit messages are the record.
