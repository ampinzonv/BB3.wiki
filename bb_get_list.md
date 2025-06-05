## Function: `bb_get_list`

Process a list of items and return a unique, sorted list or a frequency table.

---

### 🔍 Description
This function reads a list of items (one per line) from a file or STDIN and outputs either:
1. A unique sorted list of items, or
2. A table showing the frequency and relative percentage of each item (if `--frequency` is used).

---

### 📥 Input
- A plain text file where each line is a list item.
- STDIN is supported via `--input -`.

---

### 📤 Output
- By default: a sorted list of unique items.
- With `--frequency`: a table with columns: item, count, percent.

---

### 🧪 Examples

List unique items:
```bash
bb_get_list --input names.txt
```

Show frequency and percentages:
```bash
bb_get_list --input names.txt --frequency
```

Pipe input and save output:
```bash
cat names.txt | bb_get_list --input - --outfile sorted.txt
```

---

### ⚙️ Usage
```bash
bb_get_list --input FILE [--outfile FILE] [--frequency] [--quiet] [--force]
```

---

### 🧵 Options

| Option           | Description                                                              |
|------------------|--------------------------------------------------------------------------|
| `--input FILE`   | Input file or `-` for STDIN (**required**)                               |
| `--outfile FILE` | Output file (default: STDOUT)                                            |
| `--frequency`    | Show item counts and relative percentages                                |
| `--quiet`        | Suppress messages                                                        |
| `--force`        | Overwrite output file if it exists                                       |

---

### 📌 Notes
- Output is sorted alphabetically by default.
- Frequencies are based on non-empty lines only.
