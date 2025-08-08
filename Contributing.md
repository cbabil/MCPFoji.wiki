# Contributing to MCPFoji

We welcome contributions from the community! MCPFoji is open source and thrives on collaborative development. Whether you're fixing a bug, adding a new feature, or improving the documentation, your help is appreciated.

## Contribution Guidelines

To ensure a smooth collaboration process, please follow these guidelines:

1.  **Fork the repository** and create your feature branch from `main`.
2.  **Write comprehensive tests** for any new functionality or bug fixes.
3.  **Follow the existing code style** and conventions.
4.  **Document your changes** in the relevant files (e.g., this wiki).
5.  **Submit a pull request** with a clear and descriptive title and summary of your changes.

## Development Environment Setup

To get started with development, you'll need to set up a local environment. We've provided a `Makefile` to automate most of this process.

### Using the `Makefile` (Recommended)

The `Makefile` provides several useful commands for development:

1.  **Setup the environment:**
    This command will create a virtual environment and install all the necessary dependencies.

    ```bash
    make setup
    ```

2.  **Activate the virtual environment:**
    After setting up the environment, you need to activate it.

    -   On macOS and Linux:
        ```bash
        source venv/bin/activate
        ```
    -   On Windows:
        ```bash
        venv\Scripts\activate
        ```

3.  **Run the application:**
    You can run the application using the `run` target.

    ```bash
    make run
    ```
    To pass custom arguments, use `run-with`:
    ```bash
    make run-with ARGS="--transport http --port 8080"
    ```

4.  **Run tests:**
    To make sure everything is working as expected, you can run the import test.

    ```bash
    make test
    ```

5.  **Clean up:**
    To remove the virtual environment and other generated files, use the `clean` target.
    ```bash
    make clean
    ```

### Manual Setup

If you prefer to set up the environment manually, follow these steps:

1.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    ```

2.  **Activate it:**
    ```bash
    source venv/bin/activate  # Or venv\Scripts\activate on Windows
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Code Style and Linting

Please ensure your code adheres to the existing style. We use `flake8` for linting.

```bash
# Run the linter
python -m flake8 src/
```

By following these guidelines, you'll help us maintain a high-quality codebase and make the contribution process efficient for everyone.
