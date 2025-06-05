## Function: `bb_guess_db_type`

Determine the type of a BLAST database (nucleotide or protein) based on its index files.

---

### 🔍 Description
This **internal utility** function checks for the presence of specific BLAST database index files to determine whether a database is nucleotide (`nucl`) or protein (`prot`). It is useful for validating database compatibility with query sequences in functions like `bb_run_blast`.
In common cases this function is not intended to be used for final users but by the system, but it could be useful in some specific cases.

---

### 📥 Input
- A path prefix to a BLAST database (e.g., `db/mydb`)

---

### 📤 Output
- One of: `prot`, `nucl`, or `unknown`

---

### 🧪 Examples

Check database type:
```bash
bb_guess_db_type db/mydatabase
```

Output might be:
```bash
nucl
```

---

### 📌 Notes
- Protein databases have a `.pin` file.
- Nucleotide databases have a `.nin` file.
- If neither is found, the function returns `unknown`.
