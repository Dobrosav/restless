# Restless - Desktop Application

A Postman alternative built with Electron, React, and TypeScript. Features Bruno-style collection format with full Postman import/export support.

## Features

- **HTTP Methods**: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, QUERY
- **gRPC Support**: Unary and Server Streaming calls, dynamic proto definition parsing, custom metadata, and TLS (with custom CA certificate support)
- **Request Builder**: Headers, query params, body (JSON, text, form-data, x-www-form-urlencoded)
- **Authentication**: Basic Auth, Bearer Token, API Key
- **Response Viewer**: JSON formatting, headers, timing, size, syntax highlighting
- **Bruno Format**: Native .bru file support
- **Postman Import/Export**: Full compatibility with Postman collections
- **Developer Tools**: Built-in utilities including Load Tester, JSON Formatter, Epoch Converter, Hash Generator, Base64 Encode/Decode, and Regex Tester
- **Non-blocking Requests**: Background HTTP and gRPC execution with cancel support
- **Resizable Layout**: Adjustable split pane between request and response panels
- **Multi-platform**: Windows, macOS, Linux

## Prerequisites

- Node.js 22+ (CI uses Node 24)
- npm 10+

## Installation

```bash
# Clone the repository
cd restless

# Install dependencies
npm install

# Build the project
npm run build
```

## Development

### Running in Development Mode

```bash
# Start Vite dev server (runs on port 5173)
npm run dev
```

The app will open at `http://localhost:5173`

### Running with Electron

```bash
# First build the project
npm run build

# Then run Electron
npm run electron:dev
```

This opens the desktop application with the built frontend.

## Testing

The project uses **Vitest** for unit testing. The test suite covers core utilities like Bruno parser, Postman import/export, cURL import/export, code generators, and HTTP helpers.

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npx vitest

# Run tests and generate coverage report
npm run test:coverage
```

## Building for Production

### Windows (.exe)
```bash
npm run electron:build:win
```

### macOS (.zip)
```bash
npm run electron:build:mac
```

### Linux (.AppImage, .deb)
```bash
npm run electron:build:linux
```

### Build All Platforms
```bash
npm run electron:build
```

Built applications are located in the `release/` directory.

## Usage

### Opening a Workspace

1. Click the "Open" button in the sidebar
2. Select a folder to use as your workspace
3. Collections are loaded from subfolders containing `.json` request files

### Creating a Request

1. Click "+ New" in the sidebar
2. Enter the URL
3. Select HTTP method
4. Add headers, params, body as needed
5. Click "Send" or press `Ctrl+Enter`

### Importing Postman Collections

1. Place a Postman collection `.json` file in your workspace
2. The app will automatically detect and import it
3. Collections appear in the sidebar

### Exporting to Postman Format

Requests can be exported as Postman collection JSON for use in Postman.

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+Enter | Send request |
| Ctrl+S | Save request |

## Project Structure

```
restless/
├── electron/           # Electron main process
│   ├── main.ts         # App window, IPC handlers
│   └── preload.ts      # File system API
├── src/
│   ├── components/    # React components
│   │   ├── Sidebar.tsx       # Collection list
│   │   ├── RequestPanel.tsx  # Request editor
│   │   ├── ResponsePanel.tsx # Response viewer
│   │   └── DevToolsModal.tsx # Developer Tools (Load Tester, etc.)
│   ├── lib/           # Core logic
│   │   ├── httpClient.ts     # HTTP requests (axios)
│   │   ├── grpcHelpers.ts    # gRPC interpolation and config helpers
│   │   ├── bruParser.ts      # Bruno .bru format
│   │   ├── postmanImport.ts  # Postman import/export
│   │   └── loadTestEngine.ts # Core load testing engine
│   ├── stores/        # React context
│   └── types/         # TypeScript definitions
├── dist/              # Vite build output
└── release/           # Electron builder output
```

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS
- **Editor**: Monaco Editor
- **HTTP Client**: Axios
- **Desktop**: Electron 43
- **Build**: electron-builder

## License

MIT

---

If any company or individual starts using this project, feel free to open a PR to add your name to the users list.

I'm open to donations. Contact: [dobrosav.github.io](https://dobrosav.github.io)

## Users

*Add your name here via PR!*
