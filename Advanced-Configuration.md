# Advanced Configuration

For production deployments and advanced use cases, MCPFoji offers additional configuration options through environment variables.

## Environment Variables

You can control various settings in MCPFoji by setting environment variables before running the application. This is particularly useful in containerized environments like Docker.

| Variable            | Default | Description                                            |
|---------------------|---------|--------------------------------------------------------|
| `MCPFOJI_LOG_LEVEL` | `INFO`  | Sets the logging level (e.g., `DEBUG`, `INFO`, `WARN`). |
| `MCPFOJI_TIMEOUT`   | `30`    | Request timeout in seconds for the HTTP client.        |
| `MCPFOJI_RETRIES`   | `3`     | Number of retries for failed requests to the target API. |

### Example Usage

Here is how you can set these environment variables in a shell session before running the application:

```bash
# Set the log level to DEBUG for more verbose output
export MCPFOJI_LOG_LEVEL=DEBUG

# Increase the timeout to 60 seconds
export MCPFOJI_TIMEOUT=60

# Set the number of retries to 5
export MCPFOJI_RETRIES=5

# Run the application
python src/main.py --spec-url https://api.example.com/openapi.json
```

These settings provide greater control over the application's behavior, allowing you to fine-tune it for your specific needs.
