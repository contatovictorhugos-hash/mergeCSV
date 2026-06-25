# Merge CSV

> Merges multiple CSV files from a directory into a single consolidated file, de-duplicating headers automatically.

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Ecosystem](#ecosystem)
- [Contributing](#contributing)

## Overview

Merge CSV is a command-line utility that scans a directory for CSV files, sorts them alphabetically, and concatenates their contents into a single `merged.csv` output file. The tool detects and removes duplicate header rows — the header from the first file is preserved while identical headers in subsequent files are discarded. It provides detailed processing statistics including per-file row counts, total content lines, and ignored header counts. The tool is the natural complement to [Split CSV](../split-csv): split a file into parts, process them independently, then reassemble with Merge CSV.

## Architecture

The application is a single-class Java program with no external dependencies:

1. **Input** — Accepts a directory path via CLI argument or interactive prompt (defaults to the current directory).
2. **Discovery** — Scans the directory for all `.csv` files (excluding `merged.csv`), sorted alphabetically.
3. **Merge** — Reads each file sequentially, keeps the header from the first file, and skips matching headers in subsequent files.
4. **Output** — Writes the consolidated result to `merged.csv` in the same directory.

```
input-folder/
  ├── data-1.csv   (header + 10,000 rows)
  ├── data-2.csv   (header + 10,000 rows)
  └── data-3.csv   (header + 5,000 rows)
        ↓ MergeCSV
  └── merged.csv   (1 header + 25,000 rows)
```

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java (SE) |
| I/O | `java.io` (BufferedReader / BufferedWriter) |
| Build | Direct `javac` compilation (no build tool) |

## Getting Started

### Prerequisites

- Java 21+ (JDK)

### Installation

```bash
# Clone the repository
git clone https://github.com/contatovictorhugos/mergeCSV.git
cd mergeCSV
```

### Running locally

```bash
# Compile
javac src/MergeCSV.java -d out

# Run — pass the folder containing CSV files as an argument
java -cp out MergeCSV /path/to/csv/folder

# Or run interactively (prompts for folder path)
java -cp out MergeCSV
```

The merged output is written to `merged.csv` in the target directory.

## Project Structure

```
mergeCSV/
├── src/
│   └── MergeCSV.java    # Main application class
└── README.md
```

## Ecosystem

This project is part of the **Projetcs** suite. The following projects work together:

| Project | Role | Depends On |
|---|---|---|
| **key-management-service** | REST API — cryptographic key lifecycle management | PostgreSQL |
| **mail-notifier-service** | REST API — transactional email delivery with encryption | key-management-service API, PostgreSQL, Brevo |
| **fipe-csv** | REST API — FIPE vehicle pricing table to CSV export | FIPE public API |
| **bko-project** | Server-rendered web app — internal backoffice administration | PostgreSQL |
| **split-csv** | CLI tool — splits large CSV files into smaller parts | — |
| **mergeCSV** | CLI tool — merges multiple CSV files into one | — |
| **prj_extensao** | Mobile app (React Native / Expo) — Methodist church community app | Firebase |

> **This project**: `mergeCSV` is the counterpart of `split-csv`. Use Split CSV to break a large file into importable chunks, and Merge CSV to reassemble them into a single file.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'feat: add your feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request.

Please follow [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.
