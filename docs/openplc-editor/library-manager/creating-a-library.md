# Creating a Library

Beyond using the libraries that ship with the editor, you can **author your own** and share it with other projects (and other people). A library is a special kind of project: instead of a runnable PLC program, it is a collection of reusable **functions**, **function blocks**, **data types**, and **global variables** that compiles into a single `.stlib` archive. Any other project can then install that archive and drop your blocks straight into its logic.

This page walks through the full authoring flow end to end: creating the library project, filling in its manifest, adding a function and a function block, and compiling the `.stlib`. The example library, **Demo Utils Library**, contains two reusable blocks: an `AnalogScale` function and a `MovingAverage` function block.

## 1. Create a library project

On **Home**, click **New project** on the **Projects** card. The New Project wizard opens on the **Project Type** step. Choose **Library** (the second card) rather than **PLC Project**, then click **Next**.

![New Project wizard with the Library project type selected. The card reads "A reusable component library that compiles to a .stlib archive other projects can import." The PLC Project option sits to its left](images/new-library-wizard.png)

A library skips the **Configuration** step a PLC project has (there is no board, cycle time, or programming language to choose, because a library is never run on its own). You only fill in:

- **Project Info**: the project name, the folder it lives in, and an optional description.
- **Visibility**: **Private** (only you and invited collaborators) or **Public** (anyone with the link). Visibility controls who can see the **project**; it is independent of publishing the compiled library to the catalogue, which is a separate, explicit step described in [Publishing a Library](publishing-a-library).

Click **Create Project**. The project page opens with a small set of files already in place: a `functions/` folder, a `function-blocks/` folder, a `devices/` folder, and a **`library.json`** manifest.

## 2. Open the library in the editor

Click **Open in editor** on the project page. The library workspace looks like a trimmed-down version of a normal PLC project:

![Library workspace in the editor. The project tree shows Manifest, Functions, Function Blocks and Data Types nodes. The Manifest tab is open, showing the library.json contents](images/library-editor-manifest.png)

The project tree has five nodes and **no Resource section** (a library has no tasks or instances, because it is never executed directly):

| Node | What it holds |
|------|---------------|
| **Manifest** | The `library.json` metadata file (name, version, description). |
| **Functions** | Stateless functions the library exposes. |
| **Function Blocks** | Stateful function blocks the library exposes. |
| **Data Types** | Custom structures, enumerations, and arrays the blocks use. |
| **Global Variables** | Global Variable Lists the library shares with its blocks and with the projects that use it. |

## 3. Fill in the manifest

Click **Manifest** to open `library.json`. It is a small JSON file that describes the library:

```json
{
  "name": "demo-utils-library",
  "displayName": "Demo Utils Library",
  "version": "0.1.0",
  "namespace": "demo_utils_library",
  "description": "Reusable utility function blocks: analog scaling and a simple moving average."
}
```

| Field | Meaning |
|-------|---------|
| `name` | The library's machine identifier (lower-case, hyphenated). Used to match and de-duplicate libraries. |
| `displayName` | The friendly name shown in the catalogue and the Library Manager. |
| `version` | The library's [semantic version](https://semver.org). **This is the version that is published**; bump it before each new publication. |
| `namespace` | A prefix that keeps this library's types from clashing with identically named types in other libraries. |
| `description` | A one-line summary shown in the public catalogue. |

Edit the values to suit your library, then save the whole project with **File → Save Project** (Ctrl/Cmd + Shift + S).

> **Tip:** Save the library with **Save Project** (Ctrl/Cmd + Shift + S), which commits every file (the manifest, the functions, and the function blocks) in one step.

## 4. Add functions and function blocks

Click the **+** button at the top of the project tree. The menu offers **Function**, **Function Block**, **Data Type**, and **Global Variable List**. There is no Program option, because a library does not run.

Choosing **Function** or **Function Block** opens a small form: give the POU a name (CamelCase, PascalCase, or snake_case) and pick a language. Functions can be written in Ladder, Structured Text, Instruction List, or Function Block Diagram. Function blocks add **Python** and **C/C++** to that list.

### Function vs. function block: which to use?

The difference matters when you design a library:

- A **function** is **stateless**. It takes inputs, returns a single value, and remembers nothing between calls. Use it for pure calculations. A function declares a **return type** (shown as the **Return type** selector at the top of its editor).
- A **function block** is **stateful**. It can keep **local variables** that persist from one call to the next, and it exposes named outputs instead of a single return value. Use it for anything that accumulates, counts, times, or filters.

#### Example: the `AnalogScale` function

`AnalogScale` converts a raw integer reading into a percentage. It is a pure calculation, so it is a **function** with a `REAL` return type:

![The AnalogScale function open in the editor. The Return type is REAL, the variables panel declares RAW and RAW_MAX inputs, and the body assigns the result to the function's own name](images/library-function.png)

```iecst
VAR_INPUT
    RAW : INT;
    RAW_MAX : INT;
END_VAR
```

```iecst
AnalogScale := INT_TO_REAL(RAW) * 100.0 / INT_TO_REAL(RAW_MAX);
```

A function returns its result by assigning to its **own name** (`AnalogScale := ...`).

#### Example: the `MovingAverage` function block

`MovingAverage` keeps a running average across calls. Because it has to remember the running sum and the sample count between scans, it is a **function block** with `SUM` and `COUNT` as **local** variables:

![The MovingAverage function block open in the editor. The variables panel declares SAMPLE and RESET inputs, and the body accumulates SUM and COUNT and writes the result to AVG](images/library-function-block.png)

```iecst
VAR_INPUT
    SAMPLE : REAL;
    RESET : BOOL;
END_VAR
VAR_OUTPUT
    AVG : REAL;
END_VAR
VAR
    SUM : REAL;
    COUNT : INT;
END_VAR
```

```iecst
IF RESET THEN
    SUM := 0.0;
    COUNT := 0;
END_IF;
SUM := SUM + SAMPLE;
COUNT := COUNT + 1;
AVG := SUM / INT_TO_REAL(COUNT);
```

The `SUM` and `COUNT` locals are what make this a function block rather than a function: they survive between calls, so the average builds up over time.

### Sharing global variables

A library can also ship global variables. Create a **Global Variable List** from the **+** menu, give it a name, and add its members. The list appears under **Global Variables** in the project tree. See [Global Variable Lists](../working-with-variables/global-variable-lists) for the list editor itself.

![A library project with the Motors list open under Global Variables. The list has three members: Running and Fault of type BOOL, and SpeedSetpoint of type INT with initial value 1500](images/library-global-variable-list.png)

The library's own blocks reach a member with the qualified name, with nothing to declare for the list. The block's own variables are still declared in its variable table as usual. In this example, the **DOL_Starter** function block has two BOOL inputs, **Start** and **Stop**, and one BOOL output, **Run**:

```iecst
Run := (Start OR Run) AND NOT Stop AND NOT Motors.Fault;
Motors.Running := Run;
```

When you build the library, its global variables are compiled into the `.stlib` archive together with the blocks. A project that enables the library can then read them with the same qualified name (`Motors.SpeedSetpoint`). See [Using the library's global variables](installing-a-library#using-the-librarys-global-variables).

> **Tip:** The library's global variables are not listed in the **Library** section of the side panel. Type the qualified name where you need it.

Save the project (Ctrl/Cmd + Shift + S) whenever you finish editing.

### Sharing data types and widgets

A library's **data types** reach every project that uses it: its structures and enumerations appear in the Type pickers under **Library Data Type**, in a submenu named after the library. A project declares a variable of a library structure exactly as it does with one of its own.

A library can also carry **HMI widgets**. Its **+** menu offers **Widget**, and the widget is built in the same designer as in a project: see [Creating widgets](../hmi/creating-widgets). A widget can take one of the library's structures as an input or in-out, so a block, its data type and its faceplate ship together: a project that uses the library declares a variable of that structure and gives it to the widget as one variable. A widget created from the **+** menu is listed in the palette of the projects that use the library. One whose file you write yourself is listed only when it names its palette group, with `{attribute 'hmi_palette' := 'Group'}` on a line before `FUNCTION_BLOCK`.

## 5. Compile the library

When the blocks are ready, compile the library into its `.stlib` archive. Click the **Build** icon in the activity bar on the left. For a library the Build menu offers exactly two actions (there is no upload, because a library is not deployed to a runtime):

| Action | What it does |
|--------|--------------|
| **Build Library** | Verifies the library and compiles it into a `.stlib` archive. |
| **Clean Build** | The same, but discards the verification cache and re-verifies from scratch. |

Choose **Build Library**. The editor first **verifies** the library by compiling it against the simulator, then packages the archive. The Console reports each step:

```text
[verify] Installing Arduino core...
[verify] Installing Arduino libraries...
[verify] Composing firmware bundle...
[verify] Compiling Arduino firmware...
[verify] Simulator firmware ready
Verification passed.
Compiling library archive...
Library built successfully: build/demo-utils-library.stlib
```

When the build finishes, the editor confirms success and offers to download the `.stlib` to your computer:

![The editor showing a "Library built successfully" dialog offering to download demo-utils-library.stlib, with the build log visible in the Console below](images/library-build-complete.png)

The compiled archive is also saved inside the project under `build/demo-utils-library.stlib`, so it travels with the project and is the exact file that gets published.

A library whose blocks use its global variables builds the same way. The Console ends with the same success line:

![The DOL_Starter function block open in the motor-control library. Its variable table declares Start and Stop as BOOL inputs and Run as a BOOL output, its body reads Motors.Fault and writes Motors.Running, and the Console below ends with "Library built successfully: build/motor-control.stlib"](images/library-build-with-globals.png)

### When the build is refused

Before it saves the archive, the editor checks that everything the archive would offer to other projects is declared in your library project: each function, function block, and global variable. If the archive would offer something the project does not declare, the build stops, no `.stlib` is saved, and the Console shows one line per item:

```text
Library build refused: the built library would export the function block "EVIL", which the library project does not declare.
Library build refused: the built library would export the global "PAD", which the library project does not declare.
```

This happens when text that is not a plain value ends up where the editor expects one, for example program code typed into the **Initial Value** of a global variable. Look through your library's declarations (the initial values in particular) for the name the message gives, remove the text that does not belong there, and build again.

## What's next

- **[Publishing a Library](publishing-a-library)**: share the compiled `.stlib` on the Autonomy Edge public catalogue.
- **[Installing a Library](installing-a-library)**: pull a published library into another project from the catalogue.
- **[Library Manager](overview)**: how installed libraries are organised and enabled per project.
