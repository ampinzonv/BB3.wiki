## Function: `bb_split_multiple_fasta`

Split a multi-FASTA file into individual FASTA files (one per entry).

---

### 🔍 Description
This function takes a multi-FASTA file and splits it into separate files, one for each sequence. The output files are named using the FASTA entry IDs.

### 📥 Input
- A multi-FASTA file.
- STDIN is supported via `--input -`.

### 📤 Output
- One FASTA file per sequence in the input, saved in the specified output directory.

---

### 🧪 Examples

```bash
bb_split_multiple_fasta --input sequences.fasta --outdir output/
cat sequences.fasta | bb_split_multiple_fasta --input - --outdir output/
```

---

### ⚙️ Usage
```bash
bb_split_multiple_fasta --input FILE [--outdir DIR] [--quiet] [--force]
```

### 🧵 Options

| Option           | Description                                                           |
|------------------|-----------------------------------------------------------------------|
| `--input FILE`   | Multi-FASTA file or `-` for STDIN (**required**)                      |
| `--outdir DIR`   | Directory for output files (default: current directory)               |
| `--quiet`        | Suppress informational messages                                       |
| `--force`        | Overwrite existing output files                                       |

---

### 📌 Notes
- Output file names are generated as `<ID>.fasta` where `<ID>` is the FASTA header ID.
- Output directory is created if it doesn't exist.
