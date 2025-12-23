# seo-analyzer

SEO analysis and optimization tool.

## Quick Start

1. **Read CLAUDE.md first** - Contains essential rules for Claude Code
2. Follow the pre-task compliance checklist before starting any work
3. Use proper module structure under `src/main/python/`
4. Commit after every completed task

## Project Structure

```
seo-analyzer/
├── src/main/python/       # Python source code
│   ├── core/              # Core business logic
│   ├── utils/             # Utility functions
│   ├── models/            # Data models
│   ├── services/          # Service layer
│   └── api/               # API endpoints
├── src/test/              # Test files
├── docs/                  # Documentation
└── output/                # Generated outputs
```

## Development Guidelines

- **Always search first** before creating new files
- **Extend existing** functionality rather than duplicating
- **Use Task agents** for operations >30 seconds
- **Single source of truth** for all functionality

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
python -m src.main.python.core.main
```

## Testing

```bash
python -m pytest src/test/
```
