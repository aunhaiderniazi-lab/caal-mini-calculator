# CAAL Mini Calculator

A menu-based calculator written in **8086 assembly** for emu8086. It adds, subtracts, multiplies and divides two single digits, and converts one digit to an 8-bit binary number.

Written for the Computer Architecture and Assembly Language (CAAL) course, Foundation University Islamabad.

![Mini calculator running in an 8086 emulator](docs/screenshot.png)

## Features

- **1. Add** - add two digits
- **2. Subtract** - subtract two digits; negative results print a leading `-`
- **3. Multiply** - multiply two digits
- **4. Divide** - divide two digits; prints quotient + remainder
- **5. Digit to Binary** - print one digit as an 8-bit binary number; for example `5` -> `00000101`, `9` -> `00001001`
- **6. Exit** - leave the menu

### Input rules

- Operation choice: one key, `1`..`6`
- Operands: one digit, `0`..`9`, per operand
- Invalid digits are rejected and the prompt is repeated
- **Divide by zero** prints `Error: divide by zero`
- Results are printed in decimal; `print_num` prints unsigned `AX` (`0`..`65535`), subtraction adds a leading `-` when needed

## Build and run in emu8086

1. Install **emu8086**.
2. Clone or download this repository.
3. Open `calculator.asm`.
   - In emu8086, choose **New** and paste the file contents, or open `calculator.asm` directly.
4. **Build:** press **F5** / choose **Compile & Emulate**.
5. **Run:** in the emulator, press **F9** / click **Run**, or test options `1`..`5`, then choose **6. Exit**.

### Launch from PowerShell / cmd (Windows)

**Open emulator only (no source preloaded):**

```powershell
& "D:\emu8086\Emu8086.exe"
```

```bat
"D:\emu8086\Emu8086.exe"
```

**Open emulator + patched source (PowerShell):**

```powershell
git clone https://github.com/aunhaiderniazi-lab/caal-mini-calculator.git
Set-Location .\caal-mini-calculator

$Emu8086 = "D:\emu8086\Emu8086.exe"   # adjust if emu8086 is installed elsewhere
$Source  = (Resolve-Path ".\calculator.asm").Path

& $Emu8086 $Source
```

**Open emulator + patched source (cmd):**

```bat
git clone https://github.com/aunhaiderniazi-lab/caal-mini-calculator.git
cd caal-mini-calculator
"D:\emu8086\Emu8086.exe" "%CD%\calculator.asm"
```

**If already cloned (PowerShell):**

```powershell
Set-Location .\caal-mini-calculator
git pull
& "D:\emu8086\Emu8086.exe" (Resolve-Path ".\calculator.asm").Path
```

After Emu8086 opens the source, press **F5**, then **F9** in the emulator.

### Sample session: `9 / 4`

```text
Choice: 4
Enter digit 1: 9
Enter digit 2: 4
Result: 2
Remainder: 1
```

Choice `4`, digit `9`, digit `4`, then choice `6` to exit in a scripted/redirected test session. For interactive emu8086 keystrokes, enter `4`, `9`, `4`, then `6` at the successive prompts.

## Notes

- `a` and `b` hold the two single-digit operands.
- Division remainder is saved in memory `b`, not `BH`, because `print_num` uses `BX`.
- `choice`, `a`, `b`, and `promptPtr` are program data.
- `.model small`, `.stack 100h`, `.data`, `.code`, DOS interrupts `int 21h`, exit `int 21h AH=4Ch`; run in emu8086, not as a native Windows console `.com`/`.exe`.

## What changed in this patch

**Bug:** division quotient printed correctly, but `Remainder:` always printed `0`.

**Root cause:** `calc` saved `DIV` remainder in `BH`, then called `print_num`; `print_num` uses `BX` (`mov bx, 10`, `div bx`) and destroys `BH`.

**Fix in `calculator.asm`:**

```diff
     div bl
-    mov bh, ah
+    mov b, ah
     mov ah, 0
     call print_num
...
-    mov al, bh
+    mov al, b
     mov ah, 0
     call print_num
```

Remainder is saved in memory `b` instead of `BH`; `b` (original second digit) is no longer needed after `div bl`. `9 / 4` prints `Result: 2`, `Remainder: 1`.

## Verification

Patched full regression passed:

- `3 + 4 -> 7`
- `2 - 4 -> -2`
- `3 * 4 -> 12`
- `9 / 4 -> Result: 2`, `Remainder: 1`
- Divide-by-zero test (choice `4`, digit `5`, digit `0`, choice `6`) -> `Error: divide by zero`
- `5 -> Binary: 00000101`
- Source **F5 Compile & Emulate** accepted in emu8086 v2.57; emulator opened without assembler-error dialog

Repo scratch verification used temporary NASM + DOSBox conversion; original repo target remains emu8086.

## Author

Aun Haider Niazi, BS Information Engineering Technology, Foundation University Islamabad (FUSST)

## License

MIT License. See [LICENSE](LICENSE).
