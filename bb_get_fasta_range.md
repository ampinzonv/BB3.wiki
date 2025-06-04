## Function: `bb_get_fasta_range`

Extract a specific subsequence range from a FASTA entry by ID and coordinates.

---

### 🔍 Description
This function retrieves a subsequence from a FASTA entry based on start and end positions. If the file contains only one sequence, the entry ID can be auto-detected.

### 📥 Input
- A FASTA file with sequence data.
- STDIN is supported with `--input -`.

### 📤 Output
- A new FASTA record containing only the specified range.

---

### 🧪 Examples

Extract positions 10–30 from `seq1`:
```bash
bb_get_fasta_range --input db.fasta --entry seq1 --start 10 --end 30
```

Auto-detect ID when only one sequence is present:
```bash
bb_get_fasta_range --input single_seq.fasta --start 5 --end 15
```

---

### ⚙️ Usage
```bash
bb_get_fasta_range --input FILE [--entry ID] --start INT --end INT [--outfile FILE] [--quiet] [--force]
```

### 🧵 Options

| Option           | Description                                                                |
|------------------|----------------------------------------------------------------------------|
| `--input FILE`   | FASTA file or `-` for STDIN (**required**)                                 |
| `--entry ID`     | Entry ID (optional if input contains only one sequence)                    |
| `--start INT`    | Start position (1-based, inclusive) (**required**)                         |
| `--end INT`      | End position (1-based, inclusive) (**required**)                           |
| `--outfile FILE` | Output file (default: STDOUT)                                              |
| `--quiet`        | Suppress informational messages                                             |
| `--force`        | Overwrite output file if it exists                                         |

---

### 📌 Notes
- Coordinates are 1-based and inclusive.
- If `--entry` is not provided, and the file has more than one sequence, the function will abort.
