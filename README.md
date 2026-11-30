# Minimal Agent

A minimal coding agent that runs in your terminal. Built with TypeScript, React (via Ink), and the OpenRouter API.

## Features

- **Terminal-native UI** — Built with [Ink](https://github.com/vadimdemedes/ink) (React for CLI), providing a smooth REPL experience
- **Tool-calling agent** — Uses OpenRouter's API with function calling to execute tools
- **Four built-in tools**:
  - `bash` — Execute shell commands
  - `read` — Read files with line numbers, optional offset/limit
  - `write` — Write files (creates parent directories automatically)
  - `edit` — Edit files by exact string replacement
- **Conversation memory** — Maintains context across turns
- **Streaming-friendly** — Loading spinner while the agent thinks



https://github.com/user-attachments/assets/d29bb070-6f62-462f-a776-e618955ac2b7


## Architecture

```
Minimal Agent/
├── src/
│   ├── index.ts              # CLI entry point (commander + Ink render)
│   ├── api/
│   │   ├── client.ts         # OpenRouter API client (fetch wrapper)
│   │   └── types.ts          # ChatCompletion types, ToolCall, ToolDefinition
│   ├── core/
│   │   ├── agentLoop.ts      # Main agent loop: LLM → tool calls → results → repeat
│   │   ├── conversation.ts   # Conversation state management
│   │   ├── systemPrompt.ts   # System prompt with environment context
│   │   └── toolExecutor.ts   # Executes tool calls, handles errors, renders summaries
│   ├── tools/
│   │   ├── index.ts          # Tool registry, registration, JSON schema generation
│   │   ├── types.ts          # Tool interface (Zod schema + call + render methods)
│   │   ├── bash.ts           # bash tool implementation
│   │   ├── read.ts           # read tool implementation
│   │   ├── write.ts          # write tool implementation
│   │   └── edit.ts           # edit tool implementation
│   ├── ui/
│   │   ├── App.tsx           # Root Ink component
│   │   ├── REPL.tsx          # Main REPL: input handling, message display, conversation
│   │   └── components/
│   │       ├── TextInput.tsx # Text input with submit handling
│   │       └── MessageList.tsx # Message rendering (user/assistant/error + spinner)
│   └── utils/
│       └── colors.ts         # ANSI color helpers
├── package.json
├── tsconfig.json
└── .env                      # OPENROUTER_API_KEY
```

## Quick Start

### Prerequisites

- Node.js 18+
- An [OpenRouter](https://openrouter.ai/) API key

### Installation

```bash
# Clone the repository
cd min-agent

# Install dependencies
npm install

# Add your OpenRouter API key to .env
echo "OPENROUTER_API_KEY=your-key-here" > .env
```

### Running

```bash
# Development mode (with tsx)
npm run dev

# Or build and run
npm run build
npm start
```

## Usage

Once running, you'll see a prompt:

```
Minimal Agent
Type a message to chat. "exit" to quit.
> 
```

Type your coding task or question. The agent will:

1. Send your message to the LLM (via OpenRouter)
2. The LLM may call tools (bash, read, write, edit)
3. Tools execute and results are sent back to the LLM
4. Repeat until the LLM responds without tool calls
5. Display the final response

### Example Interactions

```
> Create a hello world script in Python
> Read the package.json and explain the dependencies
> Run the tests and fix any failures
> Refactor the edit tool to handle edge cases better
```

Type `exit` or `quit` to leave.

## Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `bash` | Execute a shell command | `command` (string), `timeout` (number, optional, default 30000ms) |
| `read` | Read a file with line numbers | `file_path` (string, absolute), `offset` (number, optional, 1-based), `limit` (number, optional) |
| `write` | Write content to a file | `file_path` (string, absolute), `content` (string) |
| `edit` | Edit a file by exact string replacement | `file_path` (string, absolute), `old_string` (string), `new_string` (string), `replace_all` (boolean, optional, default false) |

### Tool Design

Each tool implements the `Tool` interface (in `src/tools/types.ts`):

```typescript
interface Tool {
  name: string;
  description: string;
  inputSchema: z.ZodObject<z.ZodRawShape>;  // Zod schema for validation + JSON schema gen
  call(input: Record<string, unknown>): Promise<ToolResult>;
  renderToolCall(input: Record<string, unknown>): string;  // For UI display
  renderResult(result: ToolResult): string;                 // For UI display
}
```

Tools are registered in `src/tools/index.ts`. Adding a new tool:
1. Create `src/tools/yourTool.ts` implementing the `Tool` interface
2. Import and call `registerTool(yourTool)` in `src/tools/index.ts`

The JSON schema for OpenRouter function calling is auto-generated from the Zod schema using `z.toJSONSchema()`.

## Configuration

### Model

The model is hardcoded in `src/core/agentLoop.ts`:

```typescript
model: "openrouter/free"
```

Change this to use a different model (e.g., `"anthropic/claude-3.5-sonnet"`, `"openai/gpt-4o"`).

### System Prompt

The system prompt is defined in `src/core/systemPrompt.ts`. It includes:
- Role definition
- Environment context (working directory, platform, Node version)
- Guidelines for the agent

Customize by editing `buildSystemPrompt()`.

### Colors

ANSI colors are defined in `src/utils/colors.ts`. Modify the color functions to change the UI theme.

## Development

### Project Structure

The codebase follows a clean separation of concerns:

- **API layer** (`src/api/`) — Handles all OpenRouter communication
- **Core logic** (`src/core/`) — Agent loop, conversation management, tool execution
- **Tools** (`src/tools/`) — Self-contained tool implementations with Zod validation
- **UI** (`src/ui/`) — React/Ink components for the terminal interface

### Adding a New Tool

1. Create a new file in `src/tools/` (e.g., `grep.ts`)
2. Implement the `Tool` interface with Zod schema, `call`, `renderToolCall`, `renderResult`
3. Export and register in `src/tools/index.ts`

### Scripts

```bash
npm run dev      # Run with tsx (TypeScript execution)
npm run build    # Compile TypeScript to dist/
npm start        # Run compiled JS from dist/
```

## Dependencies

### Runtime

- `commander` — CLI argument parsing
- `dotenv` — Load `.env` file
- `ink` — React renderer for terminal UIs
- `ink-spinner` — Loading spinner component
- `ink-text-input` — Text input component for Ink
- `react` — UI framework (used by Ink)
- `zod` — Schema validation + JSON schema generation

### Development

- `typescript` — TypeScript compiler
- `tsx` — TypeScript execution for development
- `@types/node`, `@types/react` — Type definitions

## License

ISC

## Author

yashas
