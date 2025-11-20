# TimeWarp Blazor CLI

[![Unlicense](https://img.shields.io/badge/License-Unlicense-blue.svg)](UNLICENSE.md)
[![PR's Welcome](https://img.shields.io/badge/PRs%20-welcome-brightgreen.svg)](#contribute)

An experimental project that embeds a command-line interface (CLI) directly into a Blazor WebAssembly application. This creates a web-based terminal experience that runs entirely in the browser, using Microsoft's System.CommandLine library for command parsing and execution.

## 🚀 What is TimeWarp Blazor CLI?

This is a proof-of-concept that demonstrates how to build an interactive CLI inside a Blazor WebAssembly app. The project explores the possibility of bringing terminal-like functionality to the web browser, complete with:

- **Web-Based Terminal**: A CLI component that runs in your browser
- **System.CommandLine Integration**: Full command parsing, auto-completion, and help system
- **MediatR Command Handling**: Commands are executed through MediatR handlers
- **Tab Completion**: Support for tab-based command and parameter completion
- **Command History**: Terminal-style interaction with command history (in development)

## 🎯 The Experiment

The main innovation is the `Cli.razor` component that:
1. Provides a terminal-like UI in the browser
2. Uses System.CommandLine's Parser for command processing
3. Automatically discovers and registers commands via MediatR
4. Supports tab completion for commands and parameters
5. Executes commands client-side in the browser

## 📁 Key Components

- **Cli.razor**: The terminal UI component that handles user input and displays output
- **ParserBuilder.cs**: Configures System.CommandLine and auto-discovers MediatR commands
- **ConsoleCommandHandler.cs**: Bridges System.CommandLine with MediatR
- **Sample Commands**: Example command implementations showing the pattern

## 🛠️ Current Status

This is a side project/experiment. Currently implemented:
- ✅ Basic terminal UI with input/output
- ✅ Command parsing with System.CommandLine
- ✅ Tab completion for commands
- ✅ MediatR integration for command execution
- ✅ Sample commands with parameters
- 🚧 Command history navigation
- 🚧 More complex command scenarios

The rest of the codebase is from the Blazor template this was built on top of.

## 🚀 Getting Started

### Prerequisites
- [.NET 5.0 SDK](https://dotnet.microsoft.com/download/dotnet/5.0) or later
- Node.js and npm (for TypeScript/TailwindCSS builds)

### Quick Start

1. **Clone and build**
   ```bash
   git clone https://github.com/TimeWarpEngineering/timewarp-blazor-cli.git
   cd timewarp-blazor-cli
   dotnet build
   ```

2. **Run the application**
   ```bash
   dotnet run --project Source/Server/TimeWarpCli.Server.csproj
   ```

3. **Try the CLI**
   - Navigate to https://localhost:5001/counter
   - Look for the terminal-like interface on the page
   - Type commands and press Enter to execute
   - Press Tab for command completion
   - Try the sample commands: `Sample` or `Sample2` with parameters

## 💡 How It Works

The magic happens in the browser:

1. **Cli.razor Component**: Renders a terminal-style interface with input/output areas
2. **System.CommandLine Parser**: Processes commands entirely client-side
3. **MediatR Pipeline**: Commands are dispatched to handlers via MediatR
4. **Auto-Discovery**: Commands are automatically discovered from IRequestHandler implementations

Example command flow:
```
User types: Sample --Parameter1 "test" --Parameter2 42
↓
Parser parses the command and options
↓
ConsoleCommandHandler creates a SampleRequest
↓
MediatR dispatches to SampleHandler
↓
Output displayed in terminal
```

## 🧩 Adding New Commands

1. Create a Request class:
```csharp
public class MyRequest : IRequest
{
    public string MyParameter { get; set; }
}
```

2. Create a Handler:
```csharp
public class MyHandler : IRequestHandler<MyRequest>
{
    public Task<Unit> Handle(MyRequest request, CancellationToken cancellationToken)
    {
        // Your command logic here
        return Unit.Task;
    }
}
```

The command will be automatically discovered and available in the CLI!

## 📝 License

Code licensed under the [UNLICENSE](UNLICENSE.md) - This is free and unencumbered software released into the public domain.
