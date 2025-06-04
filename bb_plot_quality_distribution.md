## Function: `bb_plot_quality_distribution`

Plot ASCII histogram of average quality per read from a FASTQ file.

---

### 🔍 Description
This function computes the average quality score per read and groups them into bins (e.g. 0–9, 10–19, etc.). The distribution is displayed as an ASCII histogram.

---

### 📥 Input
- A FASTQ file or `--input -` to use STDIN.
- Gzip-compressed `.fastq.gz` files are supported.

---

### 📤 Output
- Histogram showing how many reads fall into each average quality range.

![](https://github.com/ampinzonv/BB3/blob/main/web/bb_plot_quality_distribution.png)

---

### 🧪 Examples

Use default sampling:
```bash
bb_plot_quality_distribution --input reads.fastq
```

Sample 30% and save plot:
```bash
bb_plot_quality_distribution --input reads.fastq --sample_size 30 --outfile plot.txt
```

Specify Phred offset:
```bash
bb_plot_quality_distribution --input reads.fastq --phred_offset 64
```

---

### ⚙️ Usage
```bash
bb_plot_quality_distribution --input FILE [--sample_size PCT] [--phred_offset N] [--outfile FILE] [--quiet] [--force]
```

### 🧵 Options

| Option              | Description                                                             |
|---------------------|-------------------------------------------------------------------------|
| `--input FILE`      | FASTQ file or `-` for STDIN (**required**)                              |
| `--sample_size PCT` | Percentage of reads to sample randomly (optional)                       |
| `--phred_offset N`  | ASCII offset for quality encoding (default: 33)                         |
| `--outfile FILE`    | Output file (default: STDOUT)                                           |
| `--quiet`           | Suppress informational messages                                         |
| `--force`           | Overwrite output file if it exists                                      |

---

### 📌 Notes
- Output bins include ranges: 0–9, 10–19, 20–29, ... up to 60–69.
- A quick way to inspect general sequencing quality across reads.
