# 🧠 Nervestack (NSPL) — AI-First Hackathon MVP

> **Summer School 2026 — AI for Bharat Track**
> Built at IIT Jammu in collaboration with Techible & I3C

---

## What is Nervestack?

Nervestack is a **Universal User-Oriented Programming (UOP)** language designed to be as readable as English while running with the blazing speed of C++.

### The Problem We Solve
- 95% of the world doesn't code
- Programming languages are cryptic, English-unfriendly
- AI generates code that non-programmers can't understand or modify

### Our Solution
**Natural English syntax** that anyone can read, with C++ performance underneath.

---

## Architecture

```
.nspl File → Python Lexer → Parser → AST → JSON → C++ Runtime Engine
```

| Component | Language | Role |
|-----------|----------|------|
| **Frontend** | Python 3.10+ | Lexing, parsing, AST generation |
| **Backend** | C++ | High-performance execution engine |
| **Bridge** | JSON | AST serialization between frontend/backend |
| **MVP** | HTML/CSS/JS | Interactive playground (this submission) |

---

## Language Features (71+ Keywords)

### Variables (Python-style)
```nervestack
name = "Aaditya"        # mutable variable
firm PI = 3.14          # const (immutable)
```

### Functions
```nervestack
spec greet with name:
    show "Hello, |name|!"
done

spec add with a, b giving Num:
    forward a + b
done
```

### OOP
```nervestack
blueprint Dog:
    shard name

    prep(own, dog_name):
        own~>name = dog_name
    done

    spec bark(own):
        show "|own~>name| says Woof!"
    done
done

firm my_dog = spawn Dog("Buddy")
funcall my_dog~>bark()
```

### Control Flow
```nervestack
when score >= 90:
    show "Grade A"
otherwise:
    show "Grade B"
done

traverse i from 1 to 5:
    show "Step: |i|"
done
```

### Dictionaries (KeyVal)
```nervestack
firm user = keyval {
    "name": "Aaditya",
    "age": 19,
    "role": "Luminary"
}
show "Name: |user["name"]|"
```

### Power & Math
```nervestack
result = scale 2, 8          # 2^8 = 256
result = floor 17, 3         # 17 // 3 = 5
result = residue 17, 3       # 17 % 3 = 2
```

### Bitwise Operations
```nervestack
a = 12
b = 10
show mask a, b               # AND: 12 & 10 = 8
show meld a, b               # OR:  12 | 10 = 14
show flip a, b               # XOR: 12 ^ 10 = 6
show invert a                # NOT: ~12 = -13
show grow a, 2               # Left shift:  12 << 2 = 48
show trim a, 1               # Right shift: 12 >> 1 = 6
```

### String Functions
```nervestack
msg = "Hello, Nervestack!"
len = magnitude msg           # 17
sub = snip msg, 0, 5         # "Hello"
words = part msg, ", "        # ["Hello", "Nervestack!"]
joined = knit words, " - "    # "Hello - Nervestack!"
```

### Lambda (Den)
```nervestack
double = den x: x * 2
show "double(5) = |funcall double(5)|"

spec apply with f, val:
    forward f(val)
done

triple = den x: x * 3
result = funcall apply(triple, 7)
show "apply(triple, 7) = |result|`
```

### Ternary & Walrus
```nervestack
score = 85
grade = tag score >= 90, "A", "B"     # ternary
knot x = 42                            # walrus (assign + use)
```

### Error Handling
```nervestack
attempt:
    risky_operation()
trap ConnectionError:
    show "Error: |peek|"
always:
    show "Cleanup done"
done
```

### Modules
```nervestack
toolkit MathTools:
    share spec square with x giving Num:
        forward x * x
    done
done

bring MathTools
result = funcall square(5)
```

### Concurrency
```nervestack
paral:
    show "Task 1 starting..."
    wait 1000
    show "Task 1 complete!"
hold

signal DownloadComplete
    show "File downloaded!"
listen DownloadComplete
    show "Processing file..."
```

---

## MVP Features

The web-based playground demonstrates:

1. **Syntax Highlighting** — NSPL keywords colored for readability
2. **Live Tokenization** — See how the lexer breaks code into tokens
3. **AST Visualization** — View the Abstract Syntax Tree in real-time
4. **JSON Export** — AST output ready for C++ runtime consumption
5. **Simulated Output** — Preview program execution results
6. **16 Example Programs** — From Hello World to bitwise operations
7. **71+ Keywords** — Full NSPL keyword support

---

## Why Nervestack?

| Feature | Python | C++ | Nervestack |
|---------|--------|-----|------------|
| Readable | ✅ | ❌ | ✅✅ |
| Fast | ❌ | ✅ | ✅ |
| English-like | Partial | ❌ | ✅✅ |
| OOP | ✅ | ✅ | ✅ (blueprint) |
| Error handling | try/catch | try/catch | attempt/trap |
| Bitwise ops | `& \| ^ ~ << >>` | `& \| ^ ~ << >>` | `mask meld flip invert grow trim` |
| Dict/Map | `{}` | `std::map` | `keyval {}` |
| Lambda | `lambda x: x*2` | `[](){}` | `den x: x * 2` |
| Power | `**` | `pow()` | `scale` |
| Modulo | `%` | `%` | `residue` |
| Floor div | `//` | `/` | `floor` |

---

## Keyword Reference (71+)

| Category | Keywords |
|----------|----------|
| Core | `spec`, `blueprint`, `firm`, `shard`, `has`, `does`, `prep`, `spawn`, `adopt`, `own` |
| Control | `when`, `otherwise`, `traverse`, `from`, `to`, `until`, `done`, `halt`, `proceed` |
| I/O | `show`, `ask` |
| Error | `attempt`, `trap`, `always`, `trigger`, `blame`, `peek` |
| Types | `Num`, `Text`, `On`, `Off`, `Nil`, `is`, `as`, `a`, `an` |
| Modules | `toolkit`, `plug`, `share`, `bring`, `module`, `bridge`, `inlet`, `link`, `expose` |
| OOP | `adopt`, `own`, `embed`, `solid`, `hidden`, `shielded`, `internal` |
| Concurrency | `paral`, `hold`, `signal`, `listen` |
| Functional | `den`, `funcall`, `pack`, `unpack`, `transform`, `condense` |
| Math | `floor`, `residue`, `scale`, `magnitude` |
| String | `snip`, `part`, `knit` |
| Bitwise | `mask`, `meld`, `flip`, `invert`, `grow`, `trim` |
| Logic | `both`, `either`, `and`, `or` |
| Special | `keyval`, `knot`, `tag`, `authen`, `kind`, `nick` |

---

## Team

| Name | Role | Affiliation |
|------|------|-------------|
| **Aaditya Sadhu** | Language Designer, Luminary | NNI |
| **Manohar** | Web Developer | NIT Meghalaya |
| **Amishi Koul** | Runtime Engineer | SMVDU |

---

## Quick Start

1. Open `index.html` in any browser
2. Select an example from the top bar (16 examples available)
3. Edit the code in the left panel
4. View AST/JSON/Tokens/Output in the right panel
5. Try the new features: KeyVal, Bitwise, Power, Lambda, Ternary, Walrus

---

## Built With

- **HTML5** — Single-file architecture
- **CSS3** — Cyberpunk-inspired dark theme
- **Vanilla JavaScript** — Zero dependencies, instant load

---

## License

MIT License — Nervestack Neuron Institute (NNI) © 2026

---

**🧠 Nervestack: The Easiest to Read. The Fastest to Run.**
