# MkDocs Obsidian Vault Publisher

A test project for publishing Obsidian vaults in the cloud using MkDocs. This repository explores how to convert and render Obsidian markdown files into a beautiful, navigable website using MkDocs and its plugins.

## Overview

This project contains a sample Obsidian vault with markdown files about programming languages (Swift and Kotlin). The goal is to:

1. Convert Obsidian vault structure to MkDocs format
2. Explore MkDocs plugins that enhance Obsidian-specific features
3. Publish the vault as a static website in the cloud

## Project Structure

```
content/
├── index.md                    # Main entry point
├── swift/                      # Swift programming language notes
│   ├── Swift Variables and Types.md
│   ├── Swift Functions and Closures.md
│   ├── Swift Classes and Structures.md
│   ├── Swift Protocols and Extensions.md
│   └── Clean Architecture on iOS.md
└── kotlin/                     # Kotlin programming language notes
    ├── Kotlin Variables and Types.md
    ├── Kotlin Functions and Lambdas.md
    ├── Kotlin Classes and Objects.md
    ├── Kotlin Data Classes and Sealed Classes.md
    └── Kotlin Extension Functions and Null Safety.md
```

## Obsidian Features to Support

The markdown files in this vault use several Obsidian-specific features:

- **Wiki-style links**: `[[Page Name]]` syntax for internal linking
- **YAML frontmatter**: Metadata like `title` in each file
- **Hierarchical organization**: Folders and nested structure
- **Cross-references**: Links between related topics

## MkDocs Plugins to Explore

This project will test and document various MkDocs plugins that can help render Obsidian vaults:

- **mkdocs-obsidian-plugin**: Direct Obsidian support (if available)
- **mkdocs-macros-plugin**: For processing Obsidian links
- **mkdocs-git-revision-date-plugin**: Show last modified dates
- **mkdocs-mermaid2-plugin**: Render Mermaid diagrams
- **mkdocs-material**: Beautiful Material Design theme
- **mkdocs-roamlinks-plugin**: Convert Roam/Obsidian-style links
- **mkdocs-awesome-pages-plugin**: Enhanced navigation

## Getting Started

### Prerequisites

- Python 3.7+
- pip (Python package manager)

### Installation

1. Install MkDocs and Material theme:
```bash
pip install mkdocs mkdocs-material
```

2. (Optional) Install additional plugins as needed:
```bash
pip install mkdocs-roamlinks-plugin mkdocs-git-revision-date-plugin
```

### Development

1. Start the development server:
```bash
mkdocs serve
```

2. Open your browser to `http://127.0.0.1:8000`

### Building

Build the static site:
```bash
mkdocs build
```

The site will be generated in the `site/` directory.

## Goals

- [ ] Set up basic MkDocs configuration
- [ ] Convert Obsidian wiki-links to MkDocs-compatible links
- [ ] Configure navigation structure
- [ ] Test and document useful plugins
- [ ] Deploy to cloud hosting (GitHub Pages, Netlify, etc.)
- [ ] Document the complete workflow

## Notes

This is an experimental project to find the best way to publish Obsidian vaults online. The configuration and plugin choices will evolve as we discover what works best.

## License

This is a test/learning project. Content may be educational material for demonstration purposes.

