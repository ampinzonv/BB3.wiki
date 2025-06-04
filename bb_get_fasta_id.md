## Function: `bb_get_fasta_id`

Extract sequence IDs from FASTA headers (first word after '>').

---

### 🔍 Description
This function extracts the unique identifiers (IDs) from FASTA headers. It captures only the first word after the `>` character in each header line.

### 📥 Input
- A FASTA file with one or more entries.
- Accepts input from STDIN using `--input -`.

### 📤 Output
- List of FASTA sequence IDs (without the `>` symbol), one per line.

---

### 🧪 Examples

Extract IDs from a file:
```bash
bb_get_fasta_id --input sequences.fasta
```

Using STDIN:
```bash
cat sequences.fasta | bb_get_fasta_id --input -
```

Save to file:
```bash
bb_get_fasta_id --input sequences.fasta --outfile ids.txt
```

---

### ⚙️ Usage
```bash
bb_get_fasta_id --input FILE [--outfile FILE] [--quiet] [--force]
```

### 🧵 Options

| Option           | Description                                                                |
|------------------|----------------------------------------------------------------------------|
| `--input FILE`   | Input FASTA file or `-` for STDIN (**required**)                           |
| `--outfile FILE` | Output file path (optional, default: STDOUT)                               |
| `--quiet`        | Suppress log messages                                                      |
| `--force`        | Overwrite existing output file                                             |

---

### 📌 Notes
- The ID is the first space-separated token after the `>` symbol in each header.
