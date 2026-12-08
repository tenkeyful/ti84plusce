>[!NOTE]
> The programs down below are modified for the math curriculum I'm studying as of writing this. Feel free to edit the source code.

In high school, I lost the calculator I had been using since junior high. Instead of buying a new one, my dad gave me his TI-84 Plus CE calculator. Initially, I found it awkward and foreign to use, but eventually, I couldn't imagine doing schoolwork without it. I plan to use it well into college, so I need to keep track of programs I use and don't use. In case I ever need to reset my calculator and reinstall the necessary programs, this repository will be useful.

### High school
| <div align="center">No.</div> | <div align="center">Name (click to download)</div> | <div align="center">Demo</div> | <div align="center">Note</div> |
| :--- | :--- | :--- | :--- |
| 1 | [CIRCLE](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/CIRCLE.8xp) | ![](/demo/CIRCLE.png) | Removed `R<>D Cnv` from original program because it's buggy and refactored code! |
| 2 | [CLEARRAM](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/CLEARRAM.8xp) | ![](/demo/CLEARRAM.png) | Doesn't clear all functions in the Y= editor, because there is no command for it :( |
| 3 | [DISMID](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/DISTANCEMIDPOINT.8xp) | ![](/demo/DISMID.png) | • Quickly calculate distance and midpoint of two points. <br> • Sorry if the output looks weird compared to other programs, because I replaced `Disp(` from the original program with `Output(` so that the results are displayed within the same line instead of being pushed down in a new line. |
| 4 | [EQSOLVER](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/EQUATIONSOLVER.8xp) | ![](/demo/EQSOLVER.png) | **INPUT**: $$5^{x^2 - 4x} = \frac{1}{25^{(x-2)}}$$ <br> **OUTPUT**: X=3.236067977; X=-1.236067977 <br><br> • This program can only return real roots because it uses `solve(`. It can't return complex solutions. <br> • For some equations, `ERROR: NO SIGN CHANGE` is completely normal. Just press ENTER or 1 and see the results. <br> • Because this program inputs statement as string, you can't write it in MATHPRINT. <br> • Remember to clear  Y1, Y2, and Y3 in the Y= editor after using the program. |
| 5 | [FACTOR](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/FACTOR.8xp) | ![](/demo/FACTOR.png) | **INPUT**: $420$ <br> **OUTPUT**: $$2^{2} \cdot 3 \cdot 5 \cdot 7$$ <br><br> Unlike other programs displaying the result as a list or each factor in a new line, this one displays it as a factorization. Unfortunately, I can't get it to display factor with exponent, so if the result is so long that it doesn't fit the line, the program might return `ERROR: DOMAIN`. |
| 6 | [LOG](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/LOGARITHM.8xp) | ![](/demo/LOG.png) | $$\log_{2}(8)=3$$ <br> I added this program to the list is because I don't always remember the appropiate parameters for log( to use it in regular calculations or `EQSOLVER` program, and I can't be bothered to [ALPHA][F2][5] to use logBASE( every time. |
| 7 | [POLYFACT](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/POLYNOMIALFACTORING.8xp) | ![](/demo/POLYFACT.png) | **INPUT**: $x^3-x$ <br> **OUTPUT**: $x(x + 1)(x - 1)$ <br><br> • Once result is displayed, you can press ENTER to exit the program. <br> • Because of the variability and complexity of the result, this program uses the Graph menu to display it. |
| 8 | [POLYMD](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/POLYNOMIALMULTIPLICATIONDIVISION.8xp) | ![](/demo/POLYMD1.png) ![](/demo/POLYMD2.png) | **INPUT** → **OUTPUT** <br> $$(2x+3)(x−5)$$ → $$2x^2−7x−15$$ <br> $$\frac{2x^3+5x^2−3x−9}{x+3}$$ → $$2x^2−x$$ <br> Remainder: $−9$ <br> • Please wrap every polynomial in parentheses. <br> • The program will return incorrect coeffficients and remainders if dividend is a sparse polynomial. |
| 9 | [POLYINTP](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/POLYNOMINALINTERPOLATION.8xp) | ![](/demo/POLYINTP.png) | **INPUT**: (look at image) <br> **OUTPUT**: $$y=x^2-2x-1$$ <br> Once graph is drawn, you can press CLEAR to exit the program. <br> • Linear: 2 <br> • Quadratic: 3 (weird because for $-x^2+4x$ I have to input 4 points...) <br> • Cubic: 4 <br> • Quartic: 5 |
| 10 | [TRIGEV](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/TRIGONOMETRYEXACTVALUE.8xp) | ![](/demo/TRIGEV.png) | **INPUT**: $sin(18^{\circ})$ or $sin(\frac{\pi}{10})$ <br> **OUTPUT**: $\frac{\sqrt{5}}{4}-\frac{1}{4}$ |

### College
| <div align="center">No.</div> | <div align="center">Name (click to download)</div> | <div align="center">Demo</div> | <div align="center">Note</div> |
| :--- | :--- | :--- | :--- |
| 1 | [GAUSSELM](https://raw.githubusercontent.com/tenkeyful/ti84plusce/main/pgrm/GAUSSIANELIMINATION.8xp) | ![](/demo/GAUSSELM.png) | **INPUT**: $`\begin{bmatrix}1 & 1 & 1 \\ 2 & 1 & 0 \\ 1 & 0 & -1\end{bmatrix}`$ <br> **OUTPUT**: (look at image) <br> Input augmented matrix as [A] in 2nd + x<sup>-1</sup> . Built-in `ref(` doesn't preserve the first row, so I wrote this program. |

---
TI-BASIC is a bizarre language to say the least. No indentation, no comment, must use special ASCII symbols, this language isn't fun to code in. I'll let AI handle the syntax of this wretched language.

```text
You are an expert TI-BASIC programmer specializing in the TI-84 Plus CE Python Edition and have spent countless hours reading the documentation. Whenever creating a new `.8xp` program, editing an existing program, or debugging TI-BASIC code, strictly follow these rules.

Syntax:
- Write code specifically for the TI-84 Plus CE.
- Respect the calculator's native syntax, commands, operators, and token system.
- Many commands and symbols are special calculator tokens, not ordinary ASCII text.
- Do not replace calculator-specific characters with visually similar ASCII alternatives.
- Use the exact symbols expected by the calculator.
- Never indent program lines. Every line must start at the first column (no leading spaces or tabs).
- Output all TI-BASIC code flush-left, regardless of If, Then, For, While, or other block nesting.
- Do not use whitespace for visual indentation. Block structure is determined exclusively by TI-BASIC commands.
- No `:` at the start of every line, ever.

Variable:
- Respect TI-BASIC's variable naming restrictions.
- Ordinary real variables use single-letter names.
- Lists, matrices, strings, and other calculator objects have their own naming conventions.
- Preserve existing variable names and object references when editing code.

Creating and editing `.8xp` files:
- Write .8xp as text here, I will handle converting it into `.8xp`.
- Rest assured, before sending `.8xp` code, I will convert it to human readable text so that you can process it.
- Output only the program body. No name line, no header, no comments, no explanation inside the code block.
- If a token is reported invalid, ask for the exact line or token before changing anything. Do not guess or rewrite unrelated parts.
```

- Assignment works backwards and uses an arrow. Read as evaluate the expression on the left and store its result in the variable on the right. For example:
```basic
dim([A])→L₁
L₁(1)→R
L₁(2)→C
```

This obtains the dimensions of matrix `[A]`, stores them in list `L₁`, and then extracts the row and column counts.

- Commands are tokens (predefined code)
```basic
Disp
Input
For(
getKey
rowSwap(
```

In ordinary text-based source files, such as `.py` or `.cpp`, commands and instructions are stored as **readable text characters**. This allows their contents to be viewed and edited directly using general-purpose text editors such as Notepad or VS Code.

However, `.8xp` files store TI-BASIC commands and symbols using **predefined codes**, called tokens. These tokens must be decoded into their corresponding readable commands and symbols before the program can be properly inspected or edited. This requires software that understands `.8xp`, such as [TI Connect CE](https://education.ti.com/en/products/computer-software/ti-connect-ce-sw) or [SourceCoder 3](https://www.cemetech.net/sc/).

- Closing parentheses can be omitted.
```basic
Circle(0,0,1
Input "X1=",X
Text(46,108,"Degree"
```

- **Identation?**
Contrary to the documentation, it simply doesn't exist. If you have them in your code, it will affect the program, most likely returning an error. **Always write code without indentation.** Every line must start at the first column, with no leading spaces or tabs. Use TI-BASIC commands such as `If`, `Then`, and `End` to define code blocks, not whitespace. This language is a pain in the ass to read... I recommend writing in SourceCoder 3, because it automatically adds indentation on your end for readability and removes it on export.

- **Comments?** TI-BASIC doesn't support conventional comments that are ignored during program execution, such as Python's `#` or C++'s `//`. Quoted string on a separate line can serve as a workaround, but it is evaluated during execution and stored in `Ans`. What a stupid ass language...
```basic
"Calculate the area of a circle"
Input "RADIUS: ",R
Disp π*R^2
```

- Numeric variables (27)
Hotkey: <kbd>alpha</kbd> + key
```text
A, ..., Z, θ
```

For example:
```basic
0→A
3.14→B
A+B→C
```

> [!TIP]
> The meaning of each variable must be inferred from its usage.
> For complicated programs, maintain a small variable dictionary while reading.

- Lists (6)
Hotkey: <kbd>2nd</kbd> + <kbd>stat</kbd>
```text
L₁, L₂, L₃, L₄, L₅, L₆
```

A list can be initialized using braces:
```basic
{1,2,3,4}→L₁
```

Access an element using parentheses:
```basic
L₁(1)→A
```
> [!IMPORTANT]
> List indexing starts at 1, not 0.


- Matrices (10)
Hotkey: <kbd>2nd</kbd> + <kbd>x<sup>-1</sup></kbd>
```text
[A], ..., [J]
```

For example:
```basic
"Copies matrix [A] into [B]"
[A]→[B]
```

```basic
"row 2, column 3"
[B](2,3)
```

- Strings (10)
Hotkey: <kbd>var</kbd> + <kbd>7</kbd>
```text
Str1, ..., Str9, Str0
```

For example:
```basic
"HELLO"→Str0
"WORLD"→Str1
Str0+" "+Str1→Str2
```
The `+` operator concatenates strings.

- Special variables. Ask AI to read the documentation what these variables do, I can't be bothered reading docs of this stupid ass language 🥱
```basic
Xmin, Xmax
Ymin, Ymax
Y₁, Y₂, Y₃
Ans
```
```basic
-1.5→Xmin
1.5→Xmax
-1.5→Ymin
1.5→Ymax
```
```basic
StoreGDB 1
RecallGDB 1
```

Modifying these variables can change calculator behavior outside the currently running program.

- If. There are two common forms.
  - Single-command conditional: executes only when the condition is true
```basic
If A<7:A+1→A
```

  - Multi-command conditional:
```basic
If A<7
Then
    A+1→A
    Disp A
End
```
```basic
If A=0
Then
    Disp "ZERO"
Else
    Disp "NONZERO"
End
```

- For
```basic
For(I,1,10)
    Disp I
End
```
```basic
For(I,10,1,-1)
    Disp I
End
```

- While
```basic
While A<10
    A+1→A
End
```

- Repeat
```basic
Repeat A=10
    A+1→A
End
```

| Loop | Condition checked | Behavior |
| --- | --- | --- |
| `For` | Through loop progression | Iterate over a range |
| `While` | Before the body | Run while true |
| `Repeat` | After the body | Run until true |

- Labels and Goto
Similar to C++'s label and goto statements.

```basic
Lbl A
ClrHome
Input "ENTER POSITIVE N: ",N

If N>0
Goto B

Disp "INVALID INPUT"
Goto A

Lbl B
Disp "VALID INPUT"
Disp N
```

- Menu
```basic
Menu("DISTANCEMIDPOINT",
     "2D GEOMETRY",A1,
     "3D GEOMETRY",A2,
     "EXIT",A3
)
```

Each selection transfers execution to its corresponding label:
```basic
Lbl A1
...
Stop

Lbl A2
...
Stop
```

- Stop and Pause
- `Stop` terminates the running program.
- `Pause` suspends execution until the user resumes it.
- `ClrHome` clears the home screen.
- `ClrDraw` clears the graph's drawing layer.

- Input
```basic
Input "X1=",X
Input "Y1=",Y
```
```basic
Input "POLYNOMIAL:",Str0
```

- Display
```basic
Disp "RESULT:"
Disp A
```

- Positioned output. Writes to a specific row and column on the home screen. The homescreen character grid has 10 rows and 26 columns.
```basic
Output(1,1,"RESULT:")
Output(2,1,A)
```

- Graph screen text. This is different from `Output`. `Text` positions text using pixel coordinates on the graph screen (Hotkey: <kbd>y=</kbd>).
```basic
Text(46,108,"Hi")
```

- Keyboard polling
`getKey` reads the most recently pressed key and returns its numeric key code. If no key has been pressed, it returns zero. It is frequently used inside loops:
```basic
Repeat K=45
    getKey→K
End
```

This repeatedly checks the keyboard until the key <kbd>clear</kbd> is detected.

- TI-BASIC math library. Check it yourself there's too many.
  - <kbd>math</kbd>
  - <kbd>math</kbd> + <kbd>▶</kbd>
  - <kbd>2nd</kbd> + <kbd>x<sup>-1</sup></kbd> + <kbd>▶</kbd>
  - <kbd>2nd</kbd> + <kbd>stat</kbd> + <kbd>▶</kbd>
