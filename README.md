# fl-studio-toolkit

[![Banner](banner.png)](https://atoplancer.github.io/fl-studio-landing/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://atoplancer.github.io/fl-studio-landing/)

---




A Python toolkit for automating workflows, analyzing project data, and processing files associated with FL Studio projects on Windows. Built for music producers, developers, and data enthusiasts who want programmatic access to FL Studio's project ecosystem without leaving their Python environment.

> **Note:** This toolkit interacts with FL Studio project files and the local environment. A licensed copy of FL Studio installed on Windows is required for full functionality.

---

## Table of Contents

- [Features](https://atoplancer.github.io/fl-studio-landing/)
- [Installation](https://atoplancer.github.io/fl-studio-landing/)
- [Quick Start](https://atoplancer.github.io/fl-studio-landing/)
- [Usage Examples](https://atoplancer.github.io/fl-studio-landing/)
- [Requirements](https://atoplancer.github.io/fl-studio-landing/)
- [Contributing](https://atoplancer.github.io/fl-studio-landing/)
- [License](https://atoplancer.github.io/fl-studio-landing/)

---

## Features

- 📂 **Project File Parsing** — Read and extract structured data from `.flp` (FL Studio Project) files
- 🎛️ **Pattern & Channel Analysis** — Iterate over patterns, channels, and mixer tracks programmatically
- 🔁 **Workflow Automation** — Batch-process multiple project files, rename assets, and reorganize sample libraries
- 📊 **Data Extraction** — Export BPM, time signature, plugin metadata, and note data to JSON or CSV
- 🎚️ **Mixer & FX Inspection** — Enumerate mixer slots, routing, and effect chain configurations
- 🔍 **Sample Path Resolution** — Detect missing samples and resolve or remap file paths across projects
- 🛠️ **CLI Support** — Run common operations directly from the command line without writing a script
- 🔌 **Extensible Plugin Interface** — Register custom processors to extend analysis pipelines

---

## Installation

**From PyPI (recommended):**

```bash
pip install fl-studio-toolkit
```

**From source:**

```bash
git clone https://github.com/fl-studio-toolkit/fl-studio-toolkit.git
cd fl-studio-toolkit
pip install -e ".[dev]"
```

**Optional dependencies for audio analysis:**

```bash
pip install fl-studio-toolkit[audio]
```

---

## Quick Start

```python
from fl_studio_toolkit import FLProject

# Load an FL Studio project file
project = FLProject.load("my_track.flp")

print(f"Project Title : {project.title}")
print(f"BPM           : {project.tempo}")
print(f"Time Signature: {project.time_signature}")
print(f"Channels      : {len(project.channels)}")
print(f"Patterns      : {len(project.patterns)}")
```

**Example output:**

```
Project Title : Summer Bounce v3
BPM           : 128.0
Time Signature: 4/4
Channels      : 24
Patterns      : 18
```

---

## Usage Examples

### Extract Channel and Plugin Metadata

```python
from fl_studio_toolkit import FLProject

project = FLProject.load("my_track.flp")

for channel in project.channels:
    print(f"Channel : {channel.name}")
    print(f"  Type  : {channel.type}")          # Sampler, Instrument, Audio
    print(f"  Plugin: {channel.plugin_name}")
    print(f"  Color : #{channel.color:06X}")
    print(f"  Volume: {channel.volume:.2f}")
    print()
```

---

### Export Project Data to JSON

```python
import json
from fl_studio_toolkit import FLProject
from fl_studio_toolkit.exporters import ProjectExporter

project = FLProject.load("my_track.flp")
exporter = ProjectExporter(project)

data = exporter.to_dict()

with open("project_data.json", "w") as f:
    json.dump(data, f, indent=2)

print("Project data exported to project_data.json")
```

---

### Batch Process a Project Directory

```python
from pathlib import Path
from fl_studio_toolkit import FLProject
from fl_studio_toolkit.batch import BatchProcessor

processor = BatchProcessor(source_dir=Path("./projects"))

results = processor.run(
    operations=["extract_bpm", "list_samples", "check_missing_files"],
    output_format="csv",
    output_path=Path("./reports/project_summary.csv")
)

print(f"Processed : {results.total} projects")
print(f"Warnings  : {results.warnings}")
print(f"Errors    : {results.errors}")
```

---

### Detect and Remap Missing Samples

```python
from fl_studio_toolkit import FLProject
from fl_studio_toolkit.utils import SampleResolver

project = FLProject.load("my_track.flp")
resolver = SampleResolver(project)

missing = resolver.find_missing()

print(f"Found {len(missing)} missing sample(s):\n")
for entry in missing:
    print(f"  Channel : {entry.channel_name}")
    print(f"  Expected: {entry.original_path}")
    print()

# Remap samples to a new root directory
resolver.remap(new_root="D:/Samples/Library", dry_run=True)
```

---

### Analyze Note Data from Patterns

```python
from fl_studio_toolkit import FLProject

project = FLProject.load("my_track.flp")

for pattern in project.patterns:
    print(f"Pattern: {pattern.name}")
    for note in pattern.notes:
        print(
            f"  Note {note.pitch:>3} | "
            f"Start: {note.position:.3f} | "
            f"Length: {note.length:.3f} | "
            f"Velocity: {note.velocity}"
        )
```

---

### CLI Usage

```bash
# Display project summary
fl-toolkit info my_track.flp

# Export project metadata to CSV
fl-toolkit export my_track.flp --format csv --output report.csv

# Find missing samples across all projects in a directory
fl-toolkit scan ./projects --check missing-samples

# Batch extract BPM from all .flp files
fl-toolkit batch ./projects --operation extract_bpm --output bpm_list.json
```

---

## Requirements

| Requirement | Version / Detail |
|---|---|
| **Python** | 3.8 or higher |
| **Operating System** | Windows 10 / 11 (primary); limited read-only support on macOS/Linux |
| **FL Studio** | Required for live automation features; not required for file parsing |
| `construct` | Binary file parsing (`>= 2.10`) |
| `click` | CLI interface (`>= 8.0`) |
| `pydantic` | Data validation and models (`>= 2.0`) |
| `rich` | Terminal output formatting (`>= 13.0`) |
| `pandas` *(optional)* | CSV/DataFrame export support |
| `librosa` *(optional)* | Audio file analysis (`[audio]` extra) |

---

## Project Structure

```
fl-studio-toolkit/
├── fl_studio_toolkit/
│   ├── __init__.py
│   ├── project.py          # Core FLProject class
│   ├── parser/             # Binary .flp file parsing
│   │   ├── chunks.py
│   │   └── events.py
│   ├── models/             # Pydantic data models
│   │   ├── channel.py
│   │   ├── pattern.py
│   │   └── mixer.py
│   ├── exporters.py        # JSON / CSV export
│   ├── batch.py            # Batch processing engine
│   ├── utils/
│   │   └── resolver.py     # Sample path utilities
│   └── cli.py              # Click CLI entry point
├── tests/
├── examples/
├── pyproject.toml
└── README.md
```

---

## Contributing

Contributions are welcome and appreciated. Please follow these steps:

1. **Fork** the repository and create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Install development dependencies:**
   ```bash
   pip install -e ".[dev]"
   pre-commit install
   ```

3. **Write tests** for new functionality using `pytest`:
   ```bash
   pytest tests/ -v --cov=fl_studio_toolkit
   ```

4. **Submit a pull request** with a clear description of what was changed and why.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the full code of conduct and contribution guidelines before opening a PR.

---

## Roadmap

- [ ] MIDI export from pattern note data
- [ ] Mixer routing graph visualization
- [ ] Plugin preset extraction support
- [ ] Cross-platform `.flp` read support improvements
- [ ] FL Studio scripted controller integration layer

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for full details.

---

> **Disclaimer:** `fl-studio-toolkit` is an independent open-source project and is not affiliated with, endorsed by, or officially connected to Image-Line or FL Studio in any way. FL Studio is a registered trademark of Image-Line Software.

---

## Download

**[Click here to download](https://atoplancer.github.io/fl-studio-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://atoplancer.github.io/fl-studio-landing/)**


---

## Download

**[Click here to download](https://atoplancer.github.io/fl-studio-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://atoplancer.github.io/fl-studio-landing/)**


---

## Download

**[Click here to download](https://atoplancer.github.io/fl-studio-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://atoplancer.github.io/fl-studio-landing/)**
