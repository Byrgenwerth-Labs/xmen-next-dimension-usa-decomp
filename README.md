<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg">
  <img src="docs/readme/banner-light.svg" alt="X-Men: Next Dimension. USA, a build of 2002. It kept every name. With the share of its functions and code matched so far." width="100%">
</picture>

<div align="center">

*A byte-matching decompilation of X-Men: Next Dimension*<br>
*(PlayStation 2, USA): C++ that the original compiler turns back*<br>
*into the game's own instructions, function by function.*

</div>

<div align="center">

<sub>[status](docs/status.svg) &nbsp;·&nbsp; [what the code revealed](NOTES.md) &nbsp;·&nbsp; [which C gives which code](docs/idioms.md) &nbsp;·&nbsp; [the source rules](AGENTS.md)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-how-it-works-dark.svg">
  <img src="docs/readme/heading-how-it-works-light.svg" alt="How it works" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/how-it-works-dark.svg">
  <img src="docs/readme/how-it-works-light.svg" alt="The source in src/ is compiled again with the original compiler and options, and compared with the original, function by function." width="100%">
</picture>

A byte-matching decompilation of **X-Men: Next Dimension**, PlayStation 2, a build of the American version of 2002-07-07.
Its executable still has the debug info, so types, names, source files and lines are the originals. The game is written in C++, most of it in the style of C: 86% plain functions, 23 classes with methods, 4 with virtual functions. 56 of its files aren't optimised, 128 are.

**Progress: 2,281 of 2,325 functions** of the game's own code compile to the original's bytes, 99.44% of 1,099,288 bytes. 40 more (3,152 bytes) are assembly in the original, for the vector unit; they stand in `src/` as assembly, are identical, and aren't counted. 178 of the 184 files with functions are complete, constants included, but for one text that nothing reads (see "Not done yet").
Four functions are open: `notes/open/` has the best version of each, and "Not done yet" below lists them.

NOTES.md says how the compiler was found, which odd forms the source has and why, which mistakes the original has, and what is still open.

<a id="setup"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-setup-dark.svg">
  <img src="docs/readme/heading-setup-light.svg" alt="Setup" width="100%">
</picture>

1. Put the build's executable in `orig/` as `SLUS_000.00` (22,282,123 bytes). SHA-1: `f718b407f480f8d576518ac96160c9a3dd8aa6c4`. The game as it was sold is another one, without debug info, and doesn't do.
2. Get `ee-gcc2.95.3-114` and `ee-gcc2.9-991111` from the release "compilers" of [decompme/compilers](https://github.com/decompme/compilers), each in a folder of its name under `~/ps2-compilers` in WSL:

   | Folder | |
   |---|---|
   | `ee-gcc2.95.3-114` | SN Systems' GCC, for Windows: the compiler, `lib/gcc-lib/ee/2.95.3/cc1plus.exe` (SHA-1 `17519b301da3cb84c38ad5e03c93113dd7a6a5ae`), and the assembler, `ps2eeas.exe` beside it (`74d8d0752c323e6a81217dbfc7f61f226e83d919`) |
   | `ee-gcc2.9-991111` | Sony's GCC, for Linux: only its preprocessor is used, `bin/ee-gcc`. It is the archive that ends in `.tar.xz`; the `.tar.gz` of the same name is SN's for Windows |

   For another place, change "compilers" in `config/toolchain.json`, or set `HH_COMPILERS` in both Windows and WSL. The scripts are written for Windows and run the compilers in WSL, which starts SN's Windows programs as they are; plain Linux isn't tested.
3. `python tools/extract.py`, then `python tools/build.py --types`: all 6,051 layout checks must pass, and 2,236 of 2,236 functions must get their mangled name.
4. Build the C tools with the host `gcc` in WSL: `wsl.exe -e make -C tools`. They go to `build/bin/`.
5. `python tools/compare.py` (one to two minutes) must say `2281 of 2325 functions match` and `40 more are assembly in the original, and identical`, and end with exit code 0. `wsl.exe -e build/bin/rules` must report 0 [match] findings.

You need Python 3.9 or later. `pip install capstone` adds instruction text to the listings.

<a id="working-on-a-function"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-working-dark.svg">
  <img src="docs/readme/heading-working-light.svg" alt="Working on a function" width="100%">
</picture>

```
python tools/show.py PhysicsGroupArray::GetGroupNode    # instructions with source lines, blocks, variables with registers
python tools/show.py XMen3/SOURCE/Gamecode/arcade.cpp   # a file's functions, in order
python tools/compare.py --todo 20                       # the smallest functions still to do
python tools/compare.py                                 # the gate: build what changed and compare everything
python tools/records.py arcade.cpp                      # variables and blocks in the debug info, ours against the original's (no file: all of src/)
```

The C tools run in WSL. From PowerShell, put `wsl.exe -e` in front:

```
build/bin/match PhysicsGroupArray::GetGroupNode         # compile, compare, and show what differs by statement (-a: every instruction)
build/bin/match XMen3/SOURCE/Gamecode/arcade.cpp        # one line for each function in the file
build/bin/draft navi_character_list                     # a first version, for the 56 files that aren't optimised
build/bin/near NAME                                     # near-twins of a function in this game
build/bin/rules                                         # check src/ against the source rules (exit code 1: a [match] rule is broken)
```

- A function has two names: the readable one, `VarLink::DistributeVarLists`, and the compiler's mangled one, `DistributeVarLists__7VarLinki`. The tools take both.
- Below a MATCH, `structure:` means that the bytes are right but the records of the lines suggest another form of source.
- `CONSTANTS`, `ORDER` and `DECLARE` lines are about the constants and variables of a file as a whole.
- To try an open function, copy its code from `notes/open/NAME.cpp` into its file, behind the function that the first line names.
- To use another source folder: `match -s DIR`; `HH_SRC` for `near` and `rules`; `HH_SRC` and `HH_BUILD` for `compare.py`. `HH_JOBS` limits the parallel jobs.

A function counts as matched when its length and every instruction are identical, every address points at the same function, variable or constant as in the original, and it declares the same static variables. It must also pass the [match] rules (`rules`); until then it stands in `notes/open/`, not in `src/`.
In a few places the original only shows that something stood there, not what: a comment that begins with `guess` says so, and NOTES.md, "Accepted forms", lists these functions.

<table>
<tr>
<td>
<details>
<summary><b>The progress map</b></summary>

<img src="docs/status.svg" alt="Progress map" width="780">

<sub>Left: every function in address order; green is matched, yellow-green is open. Right: every source file, sized by its functions, filled from the bottom with its matched share. Grey is assembly in the original, which is counted apart. `python tools/status_chart.py` redraws it from `config/functions.csv` and `notes/open/`. `python tools/progress_report.py FILE` writes an objdiff report for [ByteMatch](https://bytematch.dev); it counts every function, the libraries included.</sub>

<!-- status:figures -->2,281 of 2,325 functions matched (98.11%), 1,093,108 of 1,099,288 bytes (99.44%).

<!-- whole:figures -->With the libraries that the program contains: 3,108 of 3,453 functions (90.01%), 1,252,068 of 1,311,112 bytes (95.50%). [ByteMatch](https://bytematch.dev/Byrgenwerth-Labs/xmen-next-dimension-usa-decomp) shows these.

<!-- linked:figures -->Linked: 137 of 184 files, 654,384 of 1,099,288 bytes (59.53%), come out of the linker as they are in the original, with their constants and variables. [`config/linked.csv`](config/linked.csv) says why the others don't yet: a function is open, or variables stand in another order. `python tools/link.py --write` repeats it, after `tools/compare.py`. What this project doesn't have is known to the linker only by its address.

</details>
<details>
<summary><b>What is missing</b></summary>

The map and the first line of figures count the code of `src/`: 1,099,288 of the 1,335,112 bytes of code in the executable (82%). The rest isn't here:

| What | Functions | Bytes | |
|---|---|---|---|
| Libraries that come with the tools: Sony's, the C library, GCC's | 242 | 27,872 | part of every PS2 game |
| Without a name: the space between functions, and small pieces of the libraries |  | 7,004 |  |

The programs for the vector units, 14,944 bytes, are here: 2 files in [`vu/`](vu), in the language of Sony's assembler. `python tools/vu.py check orig/SLUS_000.00 vu` compares them with the original, and all are identical. The figures don't count them.

More of the program's code is in [`named/`](named), compared by the functions' names alone, because it has no debug info or isn't the studio's: minilzo 1.04, the C library (newlib 1.8.2) and GCC's own functions, not all of them; and those parts of Sony's libraries, of the C library (newlib) and of GCC's own functions that are solved in one of these projects and have exactly the same instructions here (`named/shared/`). Of its 886 functions 827 match (158,960 bytes), with everything they refer to; 59 still differ. `python tools/named.py` compiles and compares them, and [`config/named.csv`](config/named.csv) lists each with its state. These are first versions; the names of types, members, parameters and of some files are ours. The map doesn't count them; the figures with the libraries do. newlib and GCC's library are other people's work under their own licences: `named/newlib/COPYING.NEWLIB`, `named/newlib/COPYING.GCC` and the heads of the files. minilzo is other people's work under the GPL; its notice stands in its files. newlib and GCC's library are other people's work under their own licences: `named/shared/newlib/COPYING.NEWLIB`, `named/shared/newlib/COPYING.GCC` and the heads of the files.

[`config/left_out.csv`](config/left_out.csv) names every function of it.

**Before any code is left out of this project, for whatever reason, the project's owner has to be asked.** That goes for people and for AI agents alike.

</details>
<details>
<summary><b>Which files</b></summary>

`src/` is the original's `C:/Projects/`: `XMen3/SOURCE/Gamecode/arcade.cpp`, `PS2/Renderer/Character/ps2render.cpp`. `XMen3` is the game's own folder; `PS2`, `Paradox` and `Tools` have what draws, plays and loads. The files keep the spelling of the debug info. An inline function of a header stands in that header; its class stands in `include/types.h`.
Ten more files hold only variables.

**In `named/`:** minilzo and part of the C library. The rest of it and Sony's libraries have no debug info; a part of them is in `named/`.

</details>
<details>
<summary><b>Compiler</b></summary>

| | |
|---|---|
| Compiler | SN Systems' ProDG for PS2, `ee-gcc2.95.3-114` (`cc1plus.exe`), C++ |
| Assembler | SN's own, `ps2eeas.exe` of the same release |
| Preprocessor | Sony's `2.9-ee-991111` |
| Flags | `-g -G0 -fno-exceptions`, with `-O2` for 128 files and `-O0` for 56 (`config/files.csv`); assembler `-g -G0` |

NOTES.md has the evidence. There are no workarounds in the compiler.

</details>
<details>
<summary><b>Layout</b></summary>

| Path | |
|---|---|
| `src/` | the decompiled C++ and the headers with inline functions, in the original's folders |
| `include/types.h`, `functions.h`, `globals.h` | generated from the debug info; don't edit |
| `include/library.h` | our macros, and what the game uses of other people's libraries: functions, registers and values. Written by hand |
| `include/names.h` | constants that no debug record has; the first part has names from the texts of the game's asserts. Written by hand |
| `include/header_inline.h` | stands for an inline function that the original had in a header, Sony's libvu0.h or one near it; why 20 files need it is in NOTES.md |
| `include/common.h`, `wad.h` | the compiler's 128-bit types, and the constants of the game's archive files. Written by hand |
| `config/functions.csv`, `files.csv`, `variables.csv`, `symbols.csv` | generated by `extract.py` |
| `config/original_asm.csv`, `accepted.csv` | functions that were assembly in the original; single places with a form that a rule forbids, each with its evidence. `rules` and `compare.py` check them |
| `config/lost_texts.csv` | texts of the original that no code reads, so `src/` can't have them |
| `config/by_hand.csv`, `pointers.csv` | what the debug info doesn't say about types, with the evidence; `extract.py` reads them |
| `config/toolchain.json`, `game.json` | compiler and flags; the executable |
| `docs/idioms.md` | which C++ gives which instructions, compiled with this compiler |
| `notes/open/` | the best version of each function that isn't in `src/`, `NAME.cpp` |
| `NOTES.md` | what is known about the game's source and the compiler, and what is open |
| `AGENTS.md` | the source rules |

</details>
<details>
<summary><b>Is the comparison to be trusted?</b></summary>

`build/bin/mutate` plants a mistake in every matching function and compares again. One round over the source (`mutate -s src -n 1 -r 7`) and forty over the eight functions that came last planted 1,951 mistakes. 1,517 of them compiled, and 13 of these still matched. All were read, and none is a hole: they compile to the same code. NOTES.md, "Tests of the tools", names them.

`bash tools/selftest.sh`, in WSL (`wsl.exe -e bash tools/selftest.sh`, about two minutes), tests the tools: the rule checker must give exactly the 175 findings that the examples in `tools/tests/rules` ask for, and `compare.py` and `match` must accept the right examples of the other folders and report each planted mistake.
The examples have the names and types of the game, but most of their function bodies are made up; they aren't its source.

</details>
<details>
<summary><b>Not done yet</b></summary>

- Four functions are open. NOTES.md, "The open functions", says what is known about each.

  | function | file | instructions that differ | why it is open |
  |---|---|---|---|
  | Memory_Debug_Diagnostic | Memory_Manager.cpp | 3 of 3 | everything in it was compiled away but the space on the stack for a call; its text is still in the executable, its condition isn't |
  | do_combo | control.cpp | 0 of 697 | matches with an `if` for which only the choice of the registers speaks |
  | StormAnimControl | Anim_sto.cpp | 0 of 35 | matches with an `if` whose contents are made up |
  | FXGambit_ProcessDefault | newfx_gambit.cpp | 0 of 22 | matches with cases of a `switch` that are made up |

- Three files, Main.cpp, PS2Main.cpp and ps2render.cpp, have a text of 16 bytes among their constants, "m_Ticks == %i\n", that `src/` lacks. It comes from a header with a class CTimer that isn't known, and nothing reads it. Main.cpp also stands without the five texts of `PxDebug.h` for that reason. `config/lost_texts.csv` lists it for ps2render.cpp, with one more text whose code is lost.
- The game was never run for this project. What the comments say about it comes from reading the code.
- There is no link step: functions are compared one by one, and no complete executable is built.
- The names of some locals, inline functions and constants are ours, because the debug info doesn't have them. They say `// our name`.
- Several forms of source can give the same optimised code. In 42 of the functions the debug info lists other blocks than ours, or another variable. `python tools/records.py` lists all.

</details>
<details>
<summary><b>Credits</b></summary>

The tools come from the decompilations of [Hard Hitter Tennis](https://github.com/Byrgenwerth-Labs/hard-hitter-tennis-decomp), Go Go Golf and [XGRA](https://github.com/Byrgenwerth-Labs/xgra-usa-decomp). The compilers are kept by [decompme](https://github.com/decompme/compilers).

</details>
<details>
<summary><b>Licence</b></summary>

The project's own work is dedicated to the public domain under [CC0 1.0](LICENSE). That isn't every file: [LICENSE](LICENSE) names what it doesn't cover, among it code and libraries by others, which keep their own licences (some the GNU General Public License), the pictures of this page, and the game itself.

</details>
<details>
<summary><b>Disclaimer</b></summary>

No executable, picture, sound or other file of the game is in this repository, and neither is a compiler. You need your own copy of the game's executable. The texts that stand in the code are here, because the source doesn't match without them. They belong to their owners.
This is an unofficial project, not connected with the game's developer or publishers.

Rights holders who have a concern about this repository can write to the e-mail address on
[the organization's GitHub profile](https://github.com/Byrgenwerth-Labs).

</details>
</td>
</tr>
</table>
