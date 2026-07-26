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

## Language Features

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
```

---

## MVP Features

The web-based playground demonstrates:

1. **Syntax Highlighting** — NSPL keywords colored for readability
2. **Live Tokenization** — See how the lexer breaks code into tokens
3. **AST Visualization** — View the Abstract Syntax Tree in real-time
4. **JSON Export** — AST output ready for C++ runtime consumption
5. **Simulated Output** — Preview program execution results
6. **9 Example Programs** — From Hello World to full OOP demos

---

## Why Nervestack?

| Feature | Python | C++ | Nervestack |
|---------|--------|-----|------------|
| Readable | ✅ | ❌ | ✅✅ |
| Fast | ❌ | ✅ | ✅ |
| English-like | Partial | ❌ | ✅✅ |
| OOP | ✅ | ✅ | ✅ (blueprint) |
| Error handling | try/catch | try/catch | attempt/trap |

---

## Team

| Name | Role | Affiliation |
|------|------|-------------|
| **Aaditya Sadhu** | Language Designer, Luminary | NNI |
| **Manohar** | Web Developer | NIT Meghalaya |
| **Amishi Koul** | Runtime Engineer | SMVDU |

---

## Keywords (46 total)

| Category | Keywords |
|----------|----------|
| Core | `spec`, `blueprint`, `firm`, `shard`, `prep`, `spawn` |
| Control | `when`, `otherwise`, `traverse`, `until`, `done` |
| I/O | `show`, `ask` |
| OOP | `adopt`, `own`, `link`, `embed` |
| Error | `attempt`, `trap`, `conclude`, `trigger`, `peek` |
| Concurrency | `paral`, `hold`, `signal`, `listen` |
| Modules | `toolkit`, `plug`, `share`, `bring` |

---

## Quick Start

1. Open `index.html` in any browser
2. Select an example from the top bar
3. Edit the code in the left panel
4. View AST/JSON/Tokens/Output in the right panel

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