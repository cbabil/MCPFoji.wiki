# Usage Guide

This guide provides detailed information on how to use MCPFoji, including basic commands and configuration options.

## Basic Commands

MCPFoji is controlled via command-line arguments. The only required parameter is `--spec-url`, which points to the OpenAPI specification you want to use.

### Default `stdio` Transport
By default, MCPFoji uses `stdio` for communication, which is suitable for direct integration with other processes.

```bash
python src/main.py --spec-url https://api.example.com/openapi.json
```

### HTTP Transport
For web-based integrations, you can use the `http` transport.

```bash
python src/main.py --spec-url https://api.example.com/openapi.json --transport http --port 8000
```

### Server-Sent Events (SSE) Transport
For real-time applications that require server-to-client updates, the `sse` transport is available.

```bash
python src/main.py --spec-url https://api.example.com/openapi.json --transport sse --host 0.0.0.0 --port 8080
```

## Configuration Options

You can customize the behavior of MCPFoji using the following command-line parameters:

| Parameter      | Default                | Description                                     |
|----------------|------------------------|-------------------------------------------------|
| `--spec-url`   | *Required*             | URL of the OpenAPI/Swagger specification        |
| `--transport`  | `stdio`                | Transport protocol: `stdio`, `http`, or `sse`   |
| `--host`       | `127.0.0.1`            | Bind address for `http` and `sse` transports    |
| `--port`       | `8000`                 | Port number for `http` and `sse` transports     |
| `--base-url`   | `http://localhost:9990`| Base URL of the target API being wrapped        |

## Production Examples

Here are a couple of examples demonstrating how to run MCPFoji in different environments.

<details>
<summary><strong>🏢 Enterprise Setup</strong></summary>

This example shows how to run MCPFoji in a typical enterprise environment, exposing it on a specific port and connecting to a production API.

```bash
python src/main.py \
  --spec-url https://api.company.com/v1/openapi.json \
  --transport http \
  --host 0.0.0.0 \
  --port 3000 \
  --base-url https://api.company.com/v1
```
</details>

<details>
<summary><strong>🔧 Development Setup</strong></summary>

This example is for a local development setup, where both the API and MCPFoji are running on `localhost`.

```bash
python src/main.py \
  --spec-url http://localhost:8080/docs/openapi.json \
  --base-url http://localhost:8080
```
</details>
