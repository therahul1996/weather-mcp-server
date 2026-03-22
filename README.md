# Weather MCP Server

A Model Context Protocol (MCP) server that provides access to weather information from the National Weather Service (NWS) API.

## Overview

The Weather MCP Server is a TypeScript-based MCP server that enables integration with the National Weather Service API. It provides weather tools for retrieving forecasts and weather alerts for locations across the United States.

## Features

- **Weather Forecasts**: Get detailed weather forecasts by coordinates (latitude/longitude)
- **Weather Alerts**: Retrieve active weather alerts for specific US states
- **MCP Integration**: Fully compatible with the Model Context Protocol for seamless integration with MCP clients
- **Type-Safe**: Built with TypeScript and Zod for runtime schema validation

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd weather-mcp-server
```

2. Install dependencies:

```bash
npm install
```

3. Build the project:

```bash
npm run build
```

## Available Tools

### get_forecast

Retrieves a weather forecast for a specified location.

**Parameters:**

- `latitude` (number): Latitude of the location (-90 to 90)
- `longitude` (number): Longitude of the location (-180 to 180)

**Returns:** Detailed forecast including temperature, wind speed/direction, and weather conditions

**Note:** Only US locations are supported by the NWS API

**Example:**

```
get_forecast({
  latitude: 37.7749,
  longitude: -122.4194
})
```

### get_alerts

Retrieves active weather alerts for a specified US state.

**Parameters:**

- `state` (string): Two-letter state code (e.g., CA, NY, TX)

**Returns:** List of active weather alerts including event type, severity, and description

**Example:**

```
get_alerts({
  state: "CA"
})
```

## Development

### Development Mode

Start the TypeScript compiler in watch mode:

```bash
npm run dev
```

### Build

Compile TypeScript to JavaScript:

```bash
npm run build
```

This will:

- Compile all TypeScript files
- Make the built index.js executable
- Output to the `build/` directory

## Project Structure

```
weather-mcp-server/
├── src/
│   ├── index.ts              # Main server entry point
│   ├── tools/
│   │   └── tools.ts          # Tool implementations
│   ├── types/
│   │   └── types.ts          # TypeScript type definitions
│   └── utils/
│       ├── api.ts            # NWS API request utilities
│       └── formatters.ts     # Response formatting utilities
├── build/                    # Compiled JavaScript output
├── package.json
├── tsconfig.json
└── README.md
```

## Usage

The server can be instantiated and used programmatically or as a standalone MCP server via stdio transport:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { registerWeatherTools } from "./tools/tools.js";

const server = new McpServer({
  name: "weather",
  version: "1.0.0",
});

registerWeatherTools(server);
```

## CLI

The project includes a CLI command:

```bash
npx weather
```

This starts the MCP server listening on stdio.

## API Reference

The server connects to the National Weather Service API at `https://api.weather.gov`.

- **Points Endpoint**: `/points/{latitude},{longitude}` - Get grid point data for coordinates
- **Forecast Endpoint**: Retrieved from points data properties
- **Alerts Endpoint**: `/alerts?area={stateCode}` - Get alerts for a state

## Dependencies

- `@modelcontextprotocol/sdk`: MCP server implementation
- `zod`: Runtime schema validation
- `typescript`: Language and compiler
- `@types/node`: Node.js type definitions

## License

ISC
