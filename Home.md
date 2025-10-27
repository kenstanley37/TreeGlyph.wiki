🏠 Home (Main Wiki Page)
# 🌲 Welcome to the TreeGlyph Wiki

TreeGlyph is a cross-platform tool for visualizing directory trees with powerful filtering, responsive UI, and automation support.

This wiki contains:
- Setup instructions
- Architecture overview
- Contribution guidelines
- Filtering logic
- UI layout and styling
- Release notes

Let’s build something maintainable and delightful — together.



🧱 Architecture Overview
# 🧱 Architecture Overview

TreeGlyph is built with modular separation across three main projects:

- `Core/`: Shared logic, services, filtering, and diagnostics
- `UI/`: .NET MAUI app for graphical users
- `Console/`: CLI app for automation and scripting

### Key Patterns
- MVVM via `CommunityToolkit.Mvvm`
- Dependency Injection via `Microsoft.Extensions.DependencyInjection`
- Platform-specific startup logic for MAUI and WinUI3
- Modular logging and diagnostics with timestamped file output

### Filtering Engine
- Uses `.gitignore`-style patterns
- Supports global and folder-specific rules
- Regex-style exclusions planned for future versions



🛠 Setup Guide
# 🛠 Setup Guide

### Prerequisites
- Visual Studio 2022+
- .NET MAUI workload
- Windows App SDK

### Build and Run

```bash
git clone https://github.com/kenstanley37/TreeGlyph.git
cd TreeGlyph


MAUI UI
dotnet build UI/UI.csproj
dotnet run --project UI/UI.csproj


Console App
dotnet build Console/Console.csproj
dotnet run --project Console/Console.csproj



---

## 🤝 Contribution Workflow

```md
# 🤝 Contribution Workflow

We welcome contributions of all kinds!

### Branching Strategy
- `main`: Stable release branch
- `dev`: Active development
- `feature/*`: Individual features and fixes

### Steps
1. Fork the repo
2. Create a feature branch:
   ```bash
   git checkout -b feature/my-enhancement


- Make atomic commits
- Test in both UI and Console modes
- Submit a PR to dev with a clear title and description
See Code Guidelines for formatting and structure.
---

## 🎨 UI Layout and Styling

```md
# 🎨 UI Layout and Styling

TreeGlyph’s UI is built with clarity and responsiveness in mind.

### Layout
- Three-panel structure: Folder View, Tree Preview, Options Drawer
- Uses `Grid` with `ColumnDefinitions="Auto,*,Auto"`
- Accent lines removed for cleaner rhythm

### Styling
- Centralized in `ContainerStyles.xaml`
- Uses `ModalContainer`, `LogEditorStyle`, and `AccentButton`
- Supports light/dark themes via resource dictionaries

### Hot Reload Tips
- Page-level XAML updates reflect instantly
- Style file changes require app restart
📁 Filtering Logic# 📁 Filtering Logic

TreeGlyph supports `.gitignore`-style exclusion patterns.

### Pattern Types
- Wildcards: `*.log`, `*.tmp`
- Folder paths: `node_modules/`, `.vs/`
- Hidden files: `.DS_Store`, `.env`

### Global vs Local Rules
- Global rules apply across all folders
- Local rules are folder-specific
- UI supports editing and applying both

### Planned Enhancements
- Regex-style exclusions
- Named exclusion groups
📦 Release Notes# 📦 Release Notes

### v1.0.0
- Initial release
- MAUI UI and Console CLI
- Folder filtering and tree preview
- Copy and export options

### v1.1.0 (Upcoming)
- Three-panel layout
- Modular options drawer
- Style refinements and layout polish
