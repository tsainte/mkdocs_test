# MkDocs Setup for Obsidian Vaults - Complete Guide

This guide will help you set up MkDocs to publish your Obsidian vault as a beautiful website. Follow these steps on a fresh machine with a new Obsidian vault.

## Prerequisites

Before starting, ensure you have:

- **Python 3.7+** installed (check with `python3 --version`)
- **Git** installed (check with `git --version`)
- **curl** installed (usually pre-installed on macOS/Linux)

## Step 1: Install uv (Python Package Manager)

`uv` is a fast, modern Python package manager that we'll use for this project.

### On macOS and Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### On Windows:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

After installation, restart your terminal or run:

```bash
source $HOME/.cargo/env  # On macOS/Linux
```

Verify installation:

```bash
uv --version
```

## Step 2: Create Project Directory

Create a new directory for your MkDocs project:

```bash
mkdir my-obsidian-site
cd my-obsidian-site
```

## Step 3: Initialize Python Project with uv

Initialize a new Python project:

```bash
uv init
```

This creates a `pyproject.toml` file for managing dependencies.

## Step 4: Install MkDocs and Dependencies

Install MkDocs and the Material theme:

```bash
uv add mkdocs mkdocs-material
```

Install Obsidian-specific plugins and extensions:

```bash
uv add mkdocs-obsidian-bridge
uv add obsidian-media obsidian-callouts
```

This installs:
- `mkdocs` - The documentation framework
- `mkdocs-material` - Beautiful Material Design theme
- `mkdocs-obsidian-bridge` - Handles Obsidian wiki-links and path resolution
- `obsidian-media` - Embeds YouTube videos and media files
- `obsidian-callouts` - Renders Obsidian-style callouts

## Step 5: Create Project Structure

Create the directory structure for your Obsidian vault:

```bash
mkdir -p content
```

Copy your Obsidian vault markdown files into the `content/` directory. For example:

```bash
# If your Obsidian vault is at ~/Documents/MyVault
cp -r ~/Documents/MyVault/* content/
```

Or manually copy your `.md` files into the `content/` directory, preserving your folder structure.

## Step 6: Create MkDocs Configuration

Create a `mkdocs.yml` file in the project root:

```yaml
site_name: Your Site Name
site_description: A digital garden from Obsidian

# Use the Material theme
theme:
  name: material
  palette:
    # Light mode
    - scheme: default
      primary: indigo
      accent: indigo
      toggle:
        icon: material/brightness-7
        name: Switch to dark mode
    # Dark mode
    - scheme: slate
      primary: indigo
      accent: indigo
      toggle:
        icon: material/brightness-4
        name: Switch to light mode
  features:
    - navigation.tabs
    - navigation.sections
    - navigation.expand
    - navigation.top
    - search.suggest
    - search.highlight
    - content.code.annotate

# Point to your Obsidian vault content
docs_dir: content

# Plugins
plugins:
  - search
  - obsidian-bridge

# Markdown extensions
markdown_extensions:
  - pymdownx.highlight:
      anchor_linenums: true
  - pymdownx.inlinehilite
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
  - pymdownx.tabbed:
      alternate_style: true
  - admonition
  - pymdownx.details
  - attr_list
  - md_in_html
  - obsidian_media_mkdocs  # Embed YouTube videos and media files
  - obsidian_callouts  # Support Obsidian-style callouts

# Navigation structure (update this based on your vault)
nav:
  - Home: index.md
  # Add your pages here
  # Example:
  # - Section Name:
  #   - Page 1: folder/page1.md
  #   - Page 2: folder/page2.md
```

**Important:** Update the `nav` section to match your Obsidian vault structure. You can start with just your main `index.md` and add more pages as needed.

## Step 7: Create .gitignore

Create a `.gitignore` file to exclude build artifacts and virtual environment:

```bash
cat > .gitignore << 'EOF'
# Virtual environment
.venv/
venv/
env/

# MkDocs build output
site/

# Python cache
__pycache__/
*.py[cod]
*$py.class
*.so
.Python

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db
EOF
```

## Step 8: Test the Setup

Build the site to verify everything works:

```bash
uv run mkdocs build
```

If successful, you'll see:
```
INFO    -  Documentation built in X.XX seconds
```

The site will be generated in the `site/` directory.

## Step 9: Start Development Server

Start the local development server:

```bash
uv run mkdocs serve
```

Open your browser to `http://127.0.0.1:8000` to view your site.

The server automatically reloads when you make changes to your markdown files or configuration.

Press `Ctrl+C` to stop the server.

## Step 10: Configure Navigation

Edit `mkdocs.yml` and update the `nav` section to include all your pages. For example:

```yaml
nav:
  - Home: index.md
  - Programming:
    - Swift: programming/swift.md
    - Kotlin: programming/kotlin.md
  - Notes:
    - Daily Notes: notes/daily.md
```

The navigation structure should match your Obsidian vault's folder structure.

## What You Get

With this setup, your Obsidian vault will support:

✅ **Wiki-links**: `[[Page Name]]` automatically converts to proper links  
✅ **YouTube videos**: `![title](youtube.com/watch?v=...)` automatically embeds  
✅ **Callouts**: `> [!tip]`, `> [!warning]`, etc. render beautifully  
✅ **Mermaid diagrams**: Use ` ```mermaid ` code blocks  
✅ **Search**: Full-text search across all pages  
✅ **Dark mode**: Toggle between light and dark themes  

## Building for Production

When ready to deploy:

```bash
uv run mkdocs build
```

Upload the contents of the `site/` directory to any static hosting service:
- GitHub Pages
- Netlify
- Vercel
- AWS S3 + CloudFront
- Any web server

## Troubleshooting

### uv: command not found
- Restart your terminal after installing uv
- Ensure `$HOME/.cargo/bin` is in your PATH
- On macOS/Linux, run: `source $HOME/.cargo/env`

### Python version issues
- Check version: `python3 --version`
- Update `requires-python` in `pyproject.toml` if needed
- Or install the required Python version

### Plugin not found errors
- Run `uv sync` to ensure all dependencies are installed
- Check that plugin names in `mkdocs.yml` match installed packages

### Links not working
- Ensure `obsidian-bridge` plugin is enabled in `mkdocs.yml`
- Check that file paths in navigation match actual file locations
- Wiki-links `[[Page Name]]` should work automatically

### YouTube videos not embedding
- Ensure `obsidian_media_mkdocs` is in `markdown_extensions`
- Use standard YouTube URLs: `![title](youtube.com/watch?v=VIDEO_ID)`

## Next Steps

- Customize the theme colors in `mkdocs.yml`
- Add more plugins as needed (see main README for suggestions)
- Set up automated deployment (GitHub Actions, etc.)
- Customize navigation structure
- Add custom CSS if needed

## Quick Reference

| Task | Command |
|------|---------|
| Install dependencies | `uv sync` |
| Start dev server | `uv run mkdocs serve` |
| Build site | `uv run mkdocs build` |
| Check version | `uv run mkdocs --version` |
| Update dependencies | `uv sync --upgrade` |

## Additional Resources

- [MkDocs Documentation](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [mkdocs-obsidian-bridge](https://github.com/GooRoo/mkdocs-obsidian-bridge)
- [uv Documentation](https://github.com/astral-sh/uv)

