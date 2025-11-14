# MkDocs Obsidian Vault Publisher

A test project for publishing Obsidian vaults in the cloud using MkDocs. This repository explores how to convert and render Obsidian markdown files into a beautiful, navigable website using MkDocs and its plugins.

## Overview

This project contains a sample Obsidian vault with markdown files about programming languages (Swift and Kotlin). The goal is to:

1. Convert Obsidian vault structure to MkDocs format
2. Explore MkDocs plugins that enhance Obsidian-specific features
3. Publish the vault as a static website in the cloud

## Project Structure

```
.
├── mkdocs.yml                  # MkDocs configuration file
├── pyproject.toml              # Python project dependencies (uv)
├── content/                    # Obsidian vault content (docs_dir)
│   ├── index.md                # Main entry point
│   ├── swift/                  # Swift programming language notes
│   │   ├── Swift Variables and Types.md
│   │   ├── Swift Functions and Closures.md
│   │   ├── Swift Classes and Structures.md
│   │   ├── Swift Protocols and Extensions.md
│   │   └── Clean Architecture on iOS.md
│   └── kotlin/                 # Kotlin programming language notes
│       ├── Kotlin Variables and Types.md
│       ├── Kotlin Functions and Lambdas.md
│       ├── Kotlin Classes and Objects.md
│       ├── Kotlin Data Classes and Sealed Classes.md
│       └── Kotlin Extension Functions and Null Safety.md
└── README.md                   # This file
```

## Obsidian Features to Support

The markdown files in this vault use several Obsidian-specific features:

- **Wiki-style links**: `[[Page Name]]` syntax for internal linking
- **YAML frontmatter**: Metadata like `title` in each file
- **Hierarchical organization**: Folders and nested structure
- **Cross-references**: Links between related topics

## MkDocs Plugins to Explore

This project will test and document various MkDocs plugins that can help render Obsidian vaults:

### ✅ Already Explored

- **mkdocs-material**: Beautiful Material Design theme - **✅ IN USE** - Currently configured as the main theme with light/dark mode support
- **Mermaid support**: **✅ CONFIGURED** - Using `pymdownx.superfences` extension for Mermaid diagram rendering (alternative to `mkdocs-mermaid2-plugin`)
- **mkdocs-obsidian-bridge**: Comprehensive Obsidian support - **✅ IN USE** - Handles Obsidian wiki-links (`[[Page Name]]`), auto-expands incomplete paths, and detects invalid links. Replaces `mkdocs-roamlinks-plugin` with better path resolution.
- **obsidian_media_mkdocs**: Media embedding extension - **✅ IN USE** - Automatically embeds YouTube videos from standard YouTube URLs without requiring special syntax. Works with standard `![title](youtube.com/watch?v=...)` format, keeping Obsidian vaults unchanged.
- **obsidian_callouts**: Obsidian callout support - **✅ IN USE** - Renders Obsidian-style callouts (`> [!tip]`, `> [!warning]`, etc.) as styled admonitions.

### 🎯 Next to Try (Priority Order)

1. **mkdocs-git-revision-date-plugin**: Show last modified dates - **🟡 MEDIUM PRIORITY** - Useful for showing when content was last updated, helpful for digital gardens.

2. **mkdocs-awesome-pages-plugin**: Enhanced navigation - **🟡 MEDIUM PRIORITY** - Can auto-generate navigation from file structure, reducing manual configuration.

3. **mkdocs-macros-plugin**: For processing Obsidian links - **🟢 LOW PRIORITY** - Alternative approach to link processing, may be redundant since we're using obsidian-bridge.

4. **mkdocs-mermaid2-plugin**: Render Mermaid diagrams - **🟢 LOW PRIORITY** - Alternative to current `pymdownx.superfences` approach, may not be necessary.

## Getting Started

### Prerequisites

- Python 3.7+
- [uv](https://github.com/astral-sh/uv) (Modern Python package manager)

### Installation

1. Install uv (if not already installed):
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2. Initialize the project (creates `pyproject.toml`):
```bash
uv init
```

3. Add MkDocs and Material theme:
```bash
uv add mkdocs mkdocs-material
```

4. (Optional) Add additional plugins as needed:
```bash
uv add mkdocs-roamlinks-plugin mkdocs-git-revision-date-plugin
```

Note: `uv` automatically creates and manages the virtual environment. You can run commands with `uv run` without activating the environment manually.

### Development

1. Start the development server:
```bash
uv run mkdocs serve
```

2. Open your browser to `http://127.0.0.1:8000`

### Building

Build the static site:
```bash
uv run mkdocs build
```

The site will be generated in the `site/` directory.

## Configuration

The project includes a `mkdocs.yml` configuration file that:

- Sets the `docs_dir` to `content/` (where our Obsidian vault files are located)
- Configures the Material theme with light/dark mode support
- Sets up navigation structure for Swift and Kotlin sections
- Enables useful Material theme features (tabs, sections, search, etc.)
- Includes markdown extensions for code highlighting, Mermaid diagrams, and more

See the [MkDocs documentation](https://www.mkdocs.org/getting-started/) for more details on configuration options.

## Plugins and Extensions

This project uses various MkDocs plugins and markdown extensions to enhance functionality. Below is a description of each:

### Plugins

| Plugin | Description |
|--------|-------------|
| `search` | Built-in search functionality that indexes all pages and provides full-text search with instant results and highlighting |
| `obsidian-bridge` | Comprehensive Obsidian support plugin. Converts `[[Page Name]]` wiki-links to proper MkDocs links, auto-expands incomplete paths (like Obsidian does), resolves shortest paths when multiple matches exist, and marks invalid links for styling. Better than `roamlinks` plugin for Obsidian vaults. |

### Markdown Extensions

| Extension | Description |
|-----------|-------------|
| `pymdownx.highlight` | Enhanced code block syntax highlighting with support for line numbers and anchors. The `anchor_linenums: true` option makes line numbers clickable for sharing specific lines. |
| `pymdownx.inlinehilite` | Enables inline code syntax highlighting using backticks, e.g., `` `python print("hello")` `` |
| `pymdownx.superfences` | Extended fenced code blocks with support for custom fences. Configured to support Mermaid diagrams with ` ```mermaid ` blocks. |
| `pymdownx.tabbed` | Creates tabbed content blocks, allowing you to organize related content into tabs. The `alternate_style: true` provides a cleaner visual appearance. |
| `admonition` | Adds support for callout/admonition blocks (notes, warnings, tips, etc.) using syntax like `!!! note "Title"` or `!!! warning`. |
| `pymdownx.details` | Creates collapsible details/summary blocks (like HTML `<details>`), useful for hiding optional or advanced content. |
| `attr_list` | Allows adding HTML attributes to markdown elements using `{: .class #id}` syntax, enabling custom styling and CSS classes. |
| `md_in_html` | Allows markdown syntax to be used inside HTML blocks, providing more flexibility when mixing HTML and markdown. |
| `obsidian_media_mkdocs` | Automatically embeds YouTube videos, Vimeo videos, and local media files from standard URLs. Works with regular markdown image syntax `![title](youtube.com/watch?v=...)` without requiring special syntax, keeping Obsidian vaults compatible. |
| `obsidian_callouts` | Renders Obsidian-style callouts (`> [!tip]`, `> [!warning]`, `> [!note]`, etc.) as styled admonition blocks. Maintains Obsidian syntax compatibility. |

### Material Theme Features

| Feature | Description |
|---------|-------------|
| `navigation.tabs` | Displays top-level navigation items as tabs in the header for easier navigation. |
| `navigation.sections` | Groups navigation items into collapsible sections in the sidebar. |
| `navigation.expand` | Allows navigation sections to be expanded/collapsed in the sidebar. |
| `navigation.top` | Adds a "Back to top" button for long pages. |
| `search.suggest` | Provides search suggestions as you type in the search box. |
| `search.highlight` | Highlights search terms in the search results and on the page. |
| `content.code.annotate` | Adds annotations and copy buttons to code blocks for better code presentation. |

## Goals

- [x] Set up basic MkDocs configuration
- [x] Configure navigation structure
- [x] Convert Obsidian wiki-links to MkDocs-compatible links
- [x] Embed YouTube videos without changing Obsidian vault syntax
- [ ] Test and document useful plugins
- [ ] Deploy to cloud hosting (GitHub Pages, Netlify, etc.)
- [ ] Document the complete workflow

## Notes

This is an experimental project to find the best way to publish Obsidian vaults online. The configuration and plugin choices will evolve as we discover what works best.

## License

This is a test/learning project. Content may be educational material for demonstration purposes.

