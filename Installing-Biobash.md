Gracias por señalarlo. Aquí tienes el tutorial completo en formato Markdown, asegurándome de que **todo el contenido, incluyendo los pasos 3 al 5, esté correctamente formateado en Markdown**:

```markdown
# BioBASH Installation Guide

## Overview

BioBASH is a library of scripts for bioinformatics tasks written in Bash. This guide details the complete installation process, from prerequisites to installation verification.

---

## Prerequisites

Before installing BioBASH, ensure you have the following components installed:

- **Operating System**: Linux or macOS
- **Bash**: Version 4.0 or higher
- **Dependencies**:
  - `blastn` (part of the BLAST+ package)
  - `zcat`
  - `awk`
  - `sed`
  - `grep`

---

## Installation Methods

### 1. Installation Using the Automated Script

#### Step 1: Download BioBASH

Clone the GitHub repository:

```bash
git clone https://github.com/ampinzonv/BB3.git
cd BB3
```

#### Step 2: Run the Installation Script

```bash
bash biobash_install.sh
```

#### Step 3: Installation Process

The `biobash_install.sh` script performs the following operations:

1. **Environment Verification**:
   - Checks that it's running in Bash.
   - Verifies all dependencies are installed.
   - Reads the current BioBASH version from the `version` file.

2. **Confirmation and Directory Selection**:
   - Displays the BioBASH version to be installed.
   - Requests confirmation before proceeding.
   - Proposes a default installation directory (`/usr/local/bin`).
   - Allows you to specify an alternative directory.

3. **Permission Verification**:
   - Checks if the user has write permissions in the chosen directory.
   - Creates the installation directory if it doesn't exist.

4. **File Installation**:
   - Copies the main BioBASH files to the installation directory.
   - The files include:
     - `biobash_core.sh`: Core functions.
     - `file.sh`: File processing functions.
     - `blast.sh`: BLAST functions.
     - `plot_ascii.sh`: ASCII visualization functions.
     - `utility.sh`: Various utilities.
     - `load_biobash.sh`: Script to load BioBASH.
     - `test_biobash_core.sh`: Unit tests.
     - `biobash_uninstall.sh`: Uninstallation script.

5. **Bash Configuration File Update**:
   - Modifies the `.bashrc` (Linux) or `.bash_profile` (macOS) file.
   - Adds the necessary lines to load BioBASH automatically:
     ```bash
     # BioBASH integration
     export BIOBASH_HOME="/installation/path/biobash-X.Y"
     source $BIOBASH_HOME/load_biobash.sh
     ```

6. **Completion**:
   - Reports successful installation.
   - Provides instructions for loading BioBASH in the current session.

---

### 2. Manual Installation

For manual installation, follow these steps:

1. **Clone or Download the Repository**:
   ```bash
   git clone https://github.com/ampinzonv/BB3.git
   ```

2. **Create Installation Directory**:
   ```bash
   sudo mkdir -p /usr/local/bin/biobash-0.3
   ```

3. **Copy Files**:
   ```bash
   sudo cp BB3/*.sh /usr/local/bin/biobash-0.3/
   ```

4. **Configure Environment Variables**:
   - Edit your `.bashrc` (Linux) or `.bash_profile` (macOS) file:
     ```bash
     echo '# BioBASH integration' >> ~/.bashrc
     echo 'export BIOBASH_HOME="/usr/local/bin/biobash-0.3"' >> ~/.bashrc
     echo 'source $BIOBASH_HOME/load_biobash.sh' >> ~/.bashrc
     ```

5. **Load the Configuration**:
   ```bash
   source ~/.bashrc  # or ~/.bash_profile on macOS
   ```

---

## Installation Verification

To verify that BioBASH has been installed correctly:

1. **Restart your Terminal** or load the configuration:
   ```bash
   source ~/.bashrc  # or ~/.bash_profile on macOS
   ```

2. **Test a BioBASH Function**:
   ```bash
   bb_fastq_stats --help
   ```
   
   This should display the function's help message.

---

## Troubleshooting

### Common Errors and Solutions

1. **Permission Error**:
   - **Problem**: `Error: You do not have write permissions for /path/to/directory`.
   - **Solution**: Run the script with `sudo` or choose a directory where you have write permissions.

2. **Missing Dependencies**:
   - **Problem**: `Error: Required command 'blastn' not found`.
   - **Solution**: Install the BLAST+ tools:
     ```bash
     # On Ubuntu/Debian
     sudo apt-get install ncbi-blast+
     
     # On macOS with Homebrew
     brew install blast
     ```

3. **Error Loading BioBASH**:
   - **Problem**: `bb_*` commands not available after installation.
   - **Solution**: Verify that the correct lines are in your configuration file and that you've loaded it with `source`.

---

### OS-Specific Adjustments

#### For macOS:
- If you use Zsh as your default shell, modify `~/.zshrc` instead of `~/.bash_profile`.
- For `zcat`, you may need to install GNU coreutils with Homebrew:
  ```bash
  brew install coreutils
  ```

#### For Linux:
- On some distributions, you may need to explicitly install `ncbi-blast+`.
- Ensure you have sufficient permissions to write to bin.

---

## Uninstallation

To uninstall BioBASH:

1. **Run the Uninstallation Script**:
   ```bash
   bash $BIOBASH_HOME/biobash_uninstall.sh
   ```

2. **The script will**:
   - Remove BioBASH entries from your `.bashrc` or `.bash_profile` file.
   - Remove the installation directory (after confirmation).
   
3. **Restart your Terminal** or reload your configuration:
   ```bash
   source ~/.bashrc  # or ~/.bash_profile on macOS
   ```

---

## Additional Notes

- BioBASH is designed to work with common biological files such as FASTA, FASTQ, and BLAST results.
- The installation directory contains individual scripts for different functionalities.
- All functions have built-in documentation accessible with the `--help` option.
- The `$BIOBASH_HOME` variable is crucial for proper operation - do not modify it manually.

---

This detailed guide will help you correctly install BioBASH and begin using its functionalities for bioinformatic analysis from the command line.
```

### Instructions to Save as a Markdown File

1. Copy the content above.
2. Paste it into a text editor (e.g., VS Code, Sublime Text, or Notepad++).
3. Save the file with the `.md` extension, for example: `BioBASH_Installation.md`.

This file is now ready to be used in a wiki or any Markdown-compatible platform. Let me know if you need further assistance!### Instructions to Save as a Markdown File

1. Copy the content above.
2. Paste it into a text editor (e.g., VS Code, Sublime Text, or Notepad++).
3. Save the file with the `.md` extension, for example: `BioBASH_Installation.md`.

This file is now ready to be used in a wiki or any Markdown-compatible platform. Let me know if you need further assistance!