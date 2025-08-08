# Quick Start

This guide will help you get MCPFoji up and running in just a few minutes.

## System Requirements

- **Python**: 3.8 or higher
- **Package Manager**: pip or poetry
- **Network**: Internet access for fetching OpenAPI specifications

## Installation

Follow these steps to install and run MCPFoji:

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/cbabil/MCPFoji.git
    cd MCPFoji
    ```

2.  **Install dependencies:**

    We recommend using a virtual environment to manage dependencies.

    ```bash
    # Create and activate a virtual environment (optional but recommended)
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate

    # Install the required packages
    pip install -r requirements.txt
    ```
    For a more integrated development setup, you can use the `Makefile`:
    ```bash
    make setup
    ```

3.  **Run the server:**

    Once the dependencies are installed, you can start the server with a URL to an OpenAPI specification.

    ```bash
    python src/main.py --spec-url https://your-api.com/openapi.json
    ```

    > **💡 Tip**: Replace `https://your-api.com/openapi.json` with your actual OpenAPI specification URL.

For more detailed information on command-line arguments and transport options, see the [Usage](./Usage) guide.
