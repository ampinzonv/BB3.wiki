## Function: `bb_blast_reciprocal`

Perform a reciprocal BLAST between two FASTA files and return reciprocal best hits (RBH).

---

### 🔍 Description
This function runs two BLAST searches: A vs B and B vs A. It then identifies pairs of sequences that are each other's best hit. This is commonly used to infer orthology between genes or proteins from different species.

---

### 📥 Input
- `--a`: FASTA file for dataset A
- `--b`: FASTA file for dataset B

---

### 📤 Output
- A table of reciprocal best hit pairs in the format: `id_A<TAB>id_B`.

---

### 🧪 Examples

Basic reciprocal BLAST:
```bash
bb_blast_reciprocal --a species1.fasta --b species2.fasta
```

Save RBH results:
```bash
bb_blast_reciprocal --a s1.fasta --b s2.fasta --outfile rbh.tsv
```

Use 8 threads:
```bash
bb_blast_reciprocal --a s1.fasta --b s2.fasta --outfile rbh.tsv --processors 8
```

---

### ⚙️ Usage
```bash
bb_blast_reciprocal --a FILE --b FILE [--outfile FILE] [--processors N] [--quiet] [--force]
```

---

### 🧵 Options

| Option           | Description                                                               |
|------------------|---------------------------------------------------------------------------|
| `--a FILE`       | FASTA file for species A (**required**)                                   |
| `--b FILE`       | FASTA file for species B (**required**)                                   |
| `--outfile FILE` | Output file for RBH pairs (default: STDOUT)                               |
| `--processors N` | Number of threads to use in BLAST (default: 1)                            |
| `--quiet`        | Suppress messages                                                         |
| `--force`        | Overwrite output file if it exists                                        |

---

### 📌 Notes
- Internally calls `bb_run_blast` and `bb_blast_best_hit` for each direction.
- Requires makeblastdb and appropriate BLAST+ tools in your environment.
