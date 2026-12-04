# incremental C Builder

An incremental but simplistic build tool for personal projects

## Why:

When I started making stuff in C/C++ without an IDE (that compiles for you, VSCode does not) I encountered Makefile, and honestly, I hated it.
There are some cool stuff that you can do with it but is too complex and with way too many hidden and implicit rules that are just stupid (e.g. `.c.o`)

So my brain had the brillian idea of making an entire python script to compile projects the way i organize them. Cuz it was "Easier and Fun, Trust me"

I keep my files organized in specific directories, Source files in `src/`, includes in `include/`, object files (`.o`) in `obj/` and so on, Makefile make this hard for some reason (most probably I'm just too stupid / lazy to do it but nevermind).
Sometimes there are some variations from project to project, e.g. some times I use the `ext/` folder to keep libraries source files and includes, and often I use different libraries while linking

## Modus Operandis: (?)

A config file (`icb.yaml`) is usually needed. A `yaml` file that specify compiler, directories, lbraries and other compilation options.

Given the source directories (aka the directories containing source files) it attempts to compile all of the file recognized as source files (`.c`, `.cpp`, `.cxx`, `.c++`, `.cc`, `.C`, `.s`, `.S`) that have been modified since the last compilation
To know which files have been modified it computes an hash of the file itself and compares it to a saved copy of the previous compilation (the hashes are stored unceremoniously in the `files_hash` file of the profile directory)
This check is also performed recursively for every `#include` the file contain. So, if an include file is changed the modification is propagated through all the source files that use it. The includes are the ones `gcc -MM` reports: headers found through the include directories (`include_dirs`, `-I`), not the system headers (`<stdio.h>`, `-isystem`). `icb` needs Python 3.10 or newer and `gcc` (the includes are always listed with `gcc -MM`).

Different profiles are supported, they are just free floating keys in the root of the config file, that can be used via `-p profilename`.
For each profile a new subdirectory is created in the temp_dir folder to contain the object files for that specific profile avoiding different profile to poison each other (i.e. ./<temp_dir>/<pname>

Profiles are configured with 5 keys:
- compiler_args
- linker_args
- libraries_dirs
- libraries_names
- scripts
	- pre
	- post

Each of these key can be specified or not, if a key is not specified (a.k.a. not present), its value will be the default value.
Default values are empty strings for all of the keys, to overwrite the default value (for all profiles) you can specify a `default` profile.

Examples

```yaml

...

pname:
  compiler_args: -g3 -Wall ...
  linker_args: -s -flto ...
  libraries_dirs: [/path/to/library]
  libraries_names: [pthread, custom library]
  scripts:
    pre: clean

...

```

This profile `pname`, even if not specified, has a `post` script equals to `""`

```yaml

...

default:
  scripts:
    pre: clean

pname:
  compiler_args: -g3 -Wall ...
  linker_args: -s -ltco ...
  libraries_names: [pthread, raylib, ...]
  scripts:

...

```

This profile `pname` instead has a `post` script equals to `""` and a `pre` script equal to `clean`


To prevent inheriting default profile settings you can specify every key with an empty value

```yaml

...

default:
  scripts:
    pre: clean

pname:
  compiler_args: -g3 -Wall ...
  linker_args: -s -ltco ...
  libraries_names: []
  libraries_dirs: [pthread, raylib]
  scripts:
    pre:
    post:

...

```


## Process

Checks for cli switches

Loads the files hashes in an array
> If a complete compilation (`-a` switch) has been requested this step is skipped

Parse the config files and the profile, then saves the useful data in an internal dict
> The builder `cd`s in the `project_dir` so all the other dirs should be relative to that one

If the `pre` key is present in `scripts` execute the given script with the current profile name as the first argument 

Lists all of the files that are in the `source_dirs` and select only the one that can be compiled (`.c`, `.cpp`, `.cxx`, `.c++`, `.cc`, `.C`, `.s`, `.S`) and have been modified (headers are not listed, they are checked through the includes of the sources)
> If there are no files to compile the compilation is skipped, but the link and the `post` script still run

Creates a thread that calls the given compiler with all of the correct arguments for each file that needs to be compiled

When all the threads are done prints all of the compiler output
> Early exit if there is an error

Calls the given linker on the object files of the current source files and prints its output
> If a source file has been renamed or removed its old object file remains in the object profile directory but it is not linked, `--clean` removes it

If the `post` key is present in `scripts` execute the given script

Saves the new hashes that have been generated (right after the compilation, without the ones of the files that failed, so those are compiled again; a complete compilation with `-a` saves them as well)

## Makefile export

`icb -e` does not compile: it writes a `Makefile` in the project directory (`project_dir`) that builds the same thing, so the project can be built with `make` where `icb` is not available. Run it again after every change of `icb.yaml` (the objects depend on the `Makefile`, so a new one rebuilds everything).

- the variables hold the compiler, the linker, the executable and the include arguments; each profile has its own `<PROFILE>_CARGS`, `<PROFILE>_LARGS`, `<PROFILE>_LIBPATH`, `<PROFILE>_LIBNAMES` and `<PROFILE>_OBJS`
- the objects mirror the source tree (`src/net/work.c` becomes `<temp_dir>/<profile>/src/net/work.c.o`), so one generic rule per profile and per source extension compiles them all. They are not the objects `icb` makes (those have flat, hashed names), the two tools do not share them
- the headers are tracked by the compiler (`-MMD -MP`): changing one rebuilds the sources that include it
- `make <profile>` builds a profile: the `pre` script, then the objects, the link and the `post` script, in that order, also with `make -j`. A plain `make` builds the `default` profile, or the first one if there is no `default`
- `make <profile>-link` skips the scripts; `make clean` removes the temp directory and the executable, `make clean-<profile>` only the objects of a profile
- `target: lib` archives the objects (the archive is removed first, like `icb` does)

Paths with blanks or any of `: % # $ * ? [ ] \` cannot be used as targets by `make`, and a source outside the project directory (`../ext`, an absolute path) has no place in the mirrored tree: `icb -e` refuses them (exit code 13). The scripts are called as `./<script> <profile>`, `compiler_args` and `linker_args` are written quoted, as `icb` passes them.


## Known problems

NONE

## Options:

These are all of the options that can be passed to the builder

```

general options

	-a                    disregard the saved hash and rebuild the entire project
	-p <profile-name>     utilize the given profile specifies in the config file
	-e                    do not compile and export the project as a `Makefile` (see "Makefile export")
	--gen                 writes in the current directory an empty `icb.yaml` file
	-n <num-of-threads>   number of parallel threads to execute at the same time, default 12
	-h, --help            print this screen
	--clean               clean the contents of the temp dir for the given profile, if no profile was specified, remove the entire directory

printing options

	--skip-empty-reports  do not show reports that are empty
	--skip-warn-reports   do not show reports that contain only warnings
	--skip-all-reports    do not show reports

	--skip-progress       do not show the animations for compiling units
	--skip-statuses       do not show any status for compiling / done / failed compilations

	--no-colors           do not use colors for the output, same for compiler reports
```

## Exit codes

Every stage that can fail has its own exit code, so a script or a CI job can tell which one failed. The same table is at the end of `icb --help`.

| code | meaning |
| ---- | ------- |
| 0 | success |
| 1 | unexpected error (a Python traceback) |
| 2 | a compilation failed |
| 3 | the linking failed |
| 4 | the project directory (`project_dir`) does not exist |
| 5 | the config file (`icb.yaml`) is not valid |
| 6 | no source file was found |
| 7 | invalid command line |
| 8 | `--gen`: `icb.yaml` already exists |
| 9 | unknown `target` |
| 10 | the `pre` script failed (the message tells its own exit status) |
| 11 | the `post` script failed (the message tells its own exit status) |
| 12 | `--clean` could not remove the files |
| 13 | `-e` could not write the Makefile |

## the icb.yaml structure

```yaml
compiler:
  target: <what to build: exe (default), static (the same as exe) or lib (a static library, archived with the linker, e.g. `ar` with `linker_args: rcs`)>
  compiler_exe: <path to the compiler executable>
  linker_exe: <path to the linker executable>

directories:
  project_dir: <project root directory relative to where the icb is being called>
  exe_path_name: <path and name where to put the final executable>
  include_dirs: [<additional include directories to pass to the compiler>]
  source_dirs: [<directories where to search source files>]
  temp_dir: <name of the directory where to put object files>

<profile name>:
  compiler_args: <additional compiler args>
  linker_args: <additional linker args>
  libraries_dirs: [<additional libraries directories>]
  libraries_names: [<additional libraries names>]
  scripts:
    pre: <script to execute before the compilation begin>
    post: <script to execute after the compilation end>
```

### Arguments

`compiler_args` and `linker_args` are split into arguments when the file is read, and the compiler and the linker are started with that list of arguments. There is no shell involved, so:

- the value is split at the blanks (spaces and tabs) that are not inside quotes
- a pair of quotes (`"` or `'`) keeps what is inside it together, blanks included, and the quotes **stay** in the argument exactly as written: `-DNAME="a b"` is one argument and the compiler receives it with its quotes. That is what makes `-DVERSION="0.9.3"` define a string
- a quote that is never closed is an error (`icb` prints it and exits with code 1)
- a `\` is a normal character, there is no escape
- nothing is expanded or interpreted: `$VAR`, `$(command)`, `~`, `*`, `&&`, `|`, `>` and the like reach the compiler as they are

So `compiler_args: -g -DVERSION="0.9.3" -DICON="/usr/share/icons/a.png"` works as it is written. The way a shell keeps the quotes, `'-DVERSION="0.9.3"'`, does not work here: the single quotes would be part of the argument.

The value has to be a string, a list is not accepted.

### Comments

Comments are **not supported**: `#` has no special meaning in `icb.yaml`. Everything after the `:` is the value, so a `# ...` at the end of a line is part of that value (after a list, `[a, b] # ...`, it is an error), and a line that starts with `#` is read like any other line: it has to be a `key: value` line, without a `:` the file is rejected. Do not put comments in the file. For `compiler_args` and `linker_args` this matters even more: there is no shell, so a `# debug build` at the end of the value is not cut, `#`, `debug` and `build` are passed to the compiler as arguments and the build fails.

### Errors in the file

If `icb.yaml` is not valid `icb` prints the line and the reason and exits with code 5. It is not valid when:

- a line has no `:` (block lists such as `- src` are not supported either),
- a key is empty or is repeated inside the same section,
- the indentation does not match the section (keys of a section are indented the same, a section is indented more than its name),
- a list `[` is never closed (the lines of a list are indented more than its key, only the closing `]` may be at the key's indentation), or there is text after the closing `]`.

A source directory that does not exist is only a warning, but `icb` stops (exit code 6) if no source file is found at all. `icb --gen` does not overwrite an existing `icb.yaml`.
