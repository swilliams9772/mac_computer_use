# Contributing to Claude Computer Use for Mac

Thanks for your interest in contributing! Here's how to get started.

## Getting Started

1. **Fork** the repository
2. **Clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/mac_computer_use.git
   cd mac_computer_use
   ```
3. **Set up** your development environment:
   ```bash
   ./setup.sh
   source activate.sh
   ```
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Guidelines

### Code Style

- Follow [PEP 8](https://peps.python.org/pep-0008/) conventions
- Use type hints where practical
- Keep functions focused and well-named

### Adding a Custom Tool

1. Create a new file in `tools/` (e.g., `tools/your_tool.py`)
2. Inherit from `BaseAnthropicTool` in `tools/base.py`
3. Set `api_type = "custom"`
4. Implement `__call__` and `to_params` methods
5. Export from `tools/__init__.py`
6. Register in the `ToolCollection` in `loop.py`

### Testing

```bash
# Verify all imports
python -c "from tools import ComputerTool, BashTool, EditTool, AppleScriptTool, SiliconTool; print('OK')"

# Run the Streamlit app
streamlit run app.py

# Run the CLI
python cli.py --help
```

## Submitting Changes

1. Commit your changes with a clear message
2. Push to your fork
3. Open a **Pull Request** against `main`
4. Fill out the PR template
5. Wait for review

## Reporting Issues

- Use the [Bug Report](https://github.com/swilliams9772/mac_computer_use/issues/new?template=bug_report.md) template for bugs
- Use the [Feature Request](https://github.com/swilliams9772/mac_computer_use/issues/new?template=feature_request.md) template for ideas

## Code of Conduct

Be respectful and constructive. We're all here to build something great.
