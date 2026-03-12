# Binary Binder — `merge.py`

A command-line tool written in Python that merges two executable files into a
single self-contained executable which runs both programs sequentially.

---

## Table of Contents

1. [Explanation of the Binder](#1-explanation-of-the-binder)
2. [Walkthrough — Step-by-step Merge Process](#2-walkthrough--step-by-step-merge-process)
3. [Binary File Structure — ELF Format Analysis](#3-binary-file-structure--elf-format-analysis)
4. [Usage Instructions](#4-usage-instructions)
5. [Ethical and Legal Report](#5-ethical-and-legal-report)

---

## 1. Explanation of the Binder

### What is a Binary Binder?

A **binary binder** is a program that takes two (or more) executable files and
combines them into a single executable that runs all of them.  The resulting
file is entirely self-contained: it carries copies of both original programs
inside itself and launches them one after the other when invoked.

### How `merge.py` Works

The tool uses an **embed-and-execute** strategy:

```
┌─────────────────────────────────────────────────────────┐
│ merge.py                                                │
│                                                         │
│  1. Read bin1 bytes  ──► base64-encode                  │
│  2. Read bin2 bytes  ──► base64-encode                  │
│  3. Inject both into a Python script template           │
│  4. Write output script, chmod +x                       │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ bin3 (generated output script)                         │
│                                                         │
│  _BIN1 = "<base64 of bin1>"                             │
│  _BIN2 = "<base64 of bin2>"                             │
│                                                         │
│  on execution:                                          │
│    decode _BIN1 → write to /tmp/... → chmod +x → exec  │
│    decode _BIN2 → write to /tmp/... → chmod +x → exec  │
└─────────────────────────────────────────────────────────┘
```

**Key design decisions:**

| Decision | Reason |
|----------|--------|
| Base64 encoding | Lets arbitrary binary data live safely inside a text file |
| `tempfile.mkstemp()` | Creates a unique file per run — no name collisions |
| `os.unlink()` in `finally` | Guarantees cleanup even if the child process crashes |
| `#!/usr/bin/env python3` shebang | Makes the output directly executable like any binary |
| Python for the tool itself | Portable, readable, no compilation step required |

Additionally, `merge.py` parses the ELF header of each input file and prints
the architecture, type, and entry-point address before merging, giving the user
insight into the binaries being processed.

---

## 2. Walkthrough — Step-by-step Merge Process

### Step 1 — Prepare the test binaries

`bin1` and `bin2` are Python scripts with a shebang so the OS can run them
directly as executables.

```bash
make setup    # runs chmod +x on bin1, bin2, and merge.py
```

Each prints one line:

```bash
./bin1        # → Message from bin1
./bin2        # → Message from bin2
```

### Step 2 — Invoke the binder

```bash
python3 merge.py bin1 bin2 -o bin3
```

Internally, `merge.py` performs these operations:

```
1.  open("bin1", "rb")  → read all bytes into bin1_data
2.  open("bin2", "rb")  → read all bytes into bin2_data
3.  parse ELF header of bin1_data  → print info
4.  parse ELF header of bin2_data  → print info
5.  base64.b64encode(bin1_data)    → bin1_b64  (ASCII string)
6.  base64.b64encode(bin2_data)    → bin2_b64  (ASCII string)
7.  fill OUTPUT_TEMPLATE with both encoded strings
8.  write filled template to "bin3"
9.  os.chmod("bin3", 0o755)        → make it executable
```

### Step 3 — Run the merged binary

```bash
./bin3
```

The generated script runs at startup:

```
1.  base64.b64decode(_BIN1)        → raw bytes of bin1
2.  tempfile.mkstemp()             → /tmp/tmp<random>
3.  write raw bytes to temp file
4.  os.chmod(tmp_path, 0o755)
5.  subprocess.run([tmp_path])     → executes bin1, waits for exit
6.  os.unlink(tmp_path)            → delete temp file
7.  repeat steps 1-6 for _BIN2
```

Output:

```
Message from bin1
Message from bin2
```

---

## 3. Binary File Structure — ELF Format Analysis

On Linux, compiled executables use the **ELF (Executable and Linkable Format)**.
Understanding its structure is essential for any binary analysis work.

### ELF Header (first 64 bytes of every ELF file)

```
Offset  Size  Field          Description
──────  ────  ─────────────  ──────────────────────────────────────────
0x00    4     e_ident[0-3]   Magic bytes: 0x7f 'E' 'L' 'F'
0x04    1     e_ident[4]     Class:  1 = 32-bit,  2 = 64-bit
0x05    1     e_ident[5]     Data:   1 = little-endian,  2 = big-endian
0x06    1     e_ident[6]     ELF version (always 1)
0x07    1     e_ident[7]     OS/ABI  (0 = System V / Linux)
0x10    2     e_type         Type:   1 = relocatable, 2 = executable,
                                     3 = shared object, 4 = core
0x12    2     e_machine      ISA:    0x3e = x86-64,  0x28 = ARM
0x14    4     e_version      Object file version (always 1)
0x18    8*    e_entry        Entry point virtual address  (* 4 bytes on 32-bit)
0x20    8*    e_phoff        Offset of program header table
0x28    8*    e_shoff        Offset of section header table
```

### Visualising a typical x86-64 binary

```
┌──────────────────────┐ offset 0x00
│   ELF Header (64 B)  │   magic + entry point + header offsets
├──────────────────────┤ offset 0x40
│  Program Headers     │   segments loaded by the kernel (LOAD, DYNAMIC …)
├──────────────────────┤
│  .text  (code)       │   machine instructions — entry point lives here
├──────────────────────┤
│  .rodata (strings)   │   "Message from bin1\n" stored here
├──────────────────────┤
│  .data / .bss        │   mutable globals / zero-init data
├──────────────────────┤
│  Section Headers     │   used by linkers/debuggers, not needed at runtime
└──────────────────────┘
```

### How `merge.py` reads the ELF header

```python
ELF_MAGIC = b'\x7fELF'

def parse_elf_info(data):
    if data[:4] != ELF_MAGIC:          # verify magic bytes
        return None
    bits  = 32 if data[4] == 1 else 64
    endian = '<' if data[5] == 1 else '>'
    elf_type = struct.unpack_from(endian + 'H', data, 16)[0]
    entry    = struct.unpack_from(endian + 'Q', data, 24)[0]  # 64-bit
    ...
```

This gives the user a quick report like:

```
# For Python scripts (bin1, bin2):
Analysing [bin1]: format=Script (#!/usr/bin/env python3)  size=44 bytes

# For compiled ELF binaries:
Analysing [bin1]: format=ELF  arch=64-bit  type=Executable  entry=0x401060  size=16704 bytes
```

### Entry Point

The **entry point** (`e_entry`) is the virtual memory address where the OS
begins execution after loading the binary.  For a simple C program compiled
with GCC it typically points to `_start` (the C runtime startup routine), which
then calls `main()`.

In the binder context we do **not** manipulate entry points or memory layout —
we instead rely on the OS loader itself to handle each binary normally by
running them as child processes.

---

## 4. Usage Instructions

### Requirements

- Linux (any modern distribution)
- Python 3.10+ (`python3 --version`)
- `make` — only needed for the demo targets (optional)

### Set up executable permissions

```bash
make setup
# or manually:
chmod +x bin1 bin2 merge.py
```

### Run the standalone test binaries

```bash
./bin1
# Message from bin1

./bin2
# Message from bin2
```

### Run `merge.py` with no arguments (usage banner)

```bash
python3 merge.py
# Welcome to the merge program.
# Usage: merge.py source-binary1 source-binary2 -o output-binary
```

### Merge two binaries

```bash
python3 merge.py bin1 bin2 -o bin3
#   Analysing [bin1]: format=Script (#!/usr/bin/env python3)  size=44 bytes
#   Analysing [bin2]: format=Script (#!/usr/bin/env python3)  size=44 bytes
# bin1 and bin2 merged into bin3 successfully!
```

### Run the merged binary

```bash
./bin3
# Message from bin1
# Message from bin2
```

### Full demo in one command

```bash
make demo
```

### Clean up generated files

```bash
make clean
```

### Project structure

```
merge/
├── merge.py          # The binder tool (main deliverable)
├── Makefile          # Setup + demo targets
├── README.md         # This file
├── bin1              # Test executable 1 (Python script)
└── bin2              # Test executable 2 (Python script)
```

---

## 5. Ethical and Legal Report

### Purpose and Intent

This project was developed **strictly for educational purposes** as part of a
cybersecurity curriculum.  The techniques demonstrated — reading binary files,
embedding data, and launching child processes — are standard tools in the
security researcher's and systems programmer's toolkit.

### Legitimate Use Cases

| Use Case | Description |
|----------|-------------|
| Software packaging | Bundling multiple components into a single distributable |
| CTF challenges | Understanding binary formats for Capture the Flag competitions |
| Malware analysis | Learning how binders work in order to detect and defend against them |
| Reverse engineering education | Studying executable structures and execution flow |

### Potential for Misuse

Binary binders are **dual-use tools**.  The same technique used in this project
has historically been misused to:

- Attach malicious payloads to legitimate programs
- Bundle spyware or ransomware with otherwise innocent software
- Evade simple antivirus signatures by re-packaging known malware

### Ethical Responsibilities

1. **Authorization** — Never modify, bundle, or redistribute an executable you
   do not own or have explicit written permission to modify.

2. **Transparency** — Always disclose to users what is inside a bundled
   executable.  Hidden payloads are a form of deception.

3. **No harm** — Do not use these techniques to compromise systems, steal data,
   or disrupt services.

4. **Disclosure** — If you discover a vulnerability through binary analysis,
   follow responsible disclosure guidelines and notify the vendor before making
   it public.

### Legal Considerations

- **Copyright law**: Modifying or redistributing a copyrighted binary without
  permission may violate the copyright holder's rights (e.g., DMCA in the USA,
  similar statutes in the EU and elsewhere).

- **Computer fraud laws**: Deploying a binder to install unauthorized software
  on another person's computer may violate laws such as the Computer Fraud and
  Abuse Act (CFAA) in the USA, the Computer Misuse Act in the UK, or equivalent
  national legislation.

- **Terms of Service**: Many software licenses explicitly prohibit reverse
  engineering or modification of the binary.

### Recommendations for Securing Executables

| Technique | Description |
|-----------|-------------|
| Code signing | Sign binaries with a trusted certificate; verify signatures before execution |
| Hash verification | Publish SHA-256 hashes of releases; scripts/CI can verify them at install time |
| Integrity monitoring | Use tools like AIDE or Tripwire to detect unexpected changes to binaries |
| Secure distribution | Distribute only over HTTPS; avoid mirrors you do not control |
| Antivirus / EDR | Keep endpoint detection software updated to catch known binder signatures |

---

> **Disclaimer:** This project is for educational purposes only.  The author
> and institution accept no responsibility for misuse of these techniques.
> Always obtain proper authorization before analysing or modifying any binary.
