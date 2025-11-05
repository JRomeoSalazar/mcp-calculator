# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Model Context Protocol (MCP) Calculator Server implemented in PHP. It exposes calculator functionality as MCP tools and resources that can be consumed by MCP clients.

## Architecture

### Core Components

- **calculator.php**: Entry point that bootstraps the MCP server using stdio transport
  - Configures server metadata (name: "Calculator Server", version: "1.0.0")
  - Uses auto-discovery to find MCP tools/resources in the `src/` directory
  - Runs the server with `StdioTransport` for JSON-RPC communication

- **src/Mcp/Calculator/CalculatorElements.php**: Contains the actual calculator implementation
  - Uses PHP attributes (`#[McpTool]`, `#[McpResource]`) for MCP capability declaration
  - Implements two calculator tools: `add()` and `calculate()`
  - Provides a configuration resource via `getSettings()`

### MCP Integration Pattern

This project uses the `mcp/sdk` PHP library with attribute-based discovery:

1. Methods decorated with `#[McpTool]` are automatically exposed as MCP tools
2. Methods decorated with `#[McpResource]` are exposed as MCP resources
3. The server builder's `setDiscovery(__DIR__, ['src'])` scans for these attributes
4. Tool/resource metadata (name, description, parameters) is derived from PHPDoc and method signatures

## Development Commands

### Running the Server

```bash
php calculator.php
```

The server communicates via stdio using the MCP protocol (JSON-RPC messages).

### Installing Dependencies

```bash
composer install
```

### Adding New Calculator Functions

To add a new calculator tool:

1. Add a public method to `CalculatorElements` class
2. Decorate with `#[McpTool]` attribute (optionally specify custom name)
3. Add PHPDoc comments for description and parameter documentation
4. Use type hints for automatic schema generation

Example:
```php
/**
 * Calculates the power of a number.
 *
 * @param float $base The base number
 * @param float $exponent The exponent
 * @return float The result
 */
#[McpTool]
public function power(float $base, float $exponent): float
{
    return pow($base, $exponent);
}
```

## Code Organization

- `calculator.php` - Server bootstrap and configuration
- `src/Jorge/McpCalculator/Mcp/Calculator/` - Calculator implementation with MCP attributes
- `vendor/` - Composer dependencies (mcp/sdk, guzzlehttp/guzzle)
- `composer.json` - Dependencies and PSR-4 autoloading configuration (namespace: `Jorge\McpCalculator`)

## Important Notes

- The server uses stdio transport, which means it expects JSON-RPC messages on stdin and writes responses to stdout
- All logging/debugging output must go to stderr to avoid interfering with the MCP protocol
- The `mcp/sdk` dependency is currently set to `dev-main` with minimum-stability: dev
