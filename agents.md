# TimeWarp Blazor CLI - Agent Instructions

## Build Commands
- **Build:** `dotnet build`
- **Run Server:** `dotnet run --project Source/Server/TimeWarpCli.Server.csproj`
- **Watch Mode:** `dotnet watch --project Source/Server/ run`
- **Run Tests:** `dotnet test` (uses Fixie test framework)
- **Run Single Test:** `dotnet test --filter "FullyQualifiedName~TestClassName.MethodName"`

## Code Style & Conventions
- **Indentation:** 2 spaces, no tabs
- **Parameters:** Prefix with 'a' (e.g., `aParameter`) in PascalCase
- **Local Variables:** camelCase
- **Types/Classes:** PascalCase
- **Static Fields:** PascalCase with `s_` prefix
- **Using Directives:** Place inside namespace, no System.* first ordering
- **var Usage:** Only when type is apparent; explicit types for built-ins
- **Braces:** Required for multi-line blocks
- **Expression Bodies:** Use for single-line methods/properties
- **Tests:** Use Fixie framework, name pattern: `ClassName_Should` or `Method_Should_ExpectedBehavior`
- **Assertions:** Use Shouldly library (e.g., `result.ShouldBe(expected)`)
- **Features:** Follow vertical slice architecture in Features/ folders
- **Nullable:** Disabled project-wide (`<Nullable>disable</Nullable>`)
- **Errors:** TreatWarningsAsErrors enabled - fix all warnings