## Overview

## Usage

### Initialization

```c#
CommandManager.Initialize(CommandExecutionContexts.Browser);

CommandManager.Initialize(CommandExecutionContexts.Sidebar);

CommandManager.Initialize(CommandExecutionContexts.Home); // Temporary

CommandManager.Initialize(CommandExecutionContexts.Tabs);
```

### Execute a command

```c#
// Sync
if (CommandManager.NavigateBack.CanExecute())
    CommandManager.NavigateBack.Execute();

// Async
if (async CommandManager.NavigateBack.CanExecuteAsync())
    async CommandManager.NavigateBack.ExecuteAsync();

// Sync with parameter
if (CommandManager.NavigateBack.CanExecute(parameter))
    CommandManager.NavigateBack.Execute(parameter);
```

### Cresting a new command

```c#
[RichCommand]
internal class NavigateBackAction : IAction
{
    // Only can executes with the Browser context
    public static CommandExecutionContext ExecutableContexts = CommandExecutionContext.Browser;

    public Task ExecuteAsync(CommandExecutionContexts context, object? parameter)
    {
        if (!ExecutableContexts.HasFlag(context)
            return throw new InvalidOperarionException($"This command cannot be executed with the given context: {context}");

        // Execute...
    }
}
```

## Source generator

### RichCommandAttribute

```c#
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public sealed class RichCommandAttribute : Attribute {}
```

```c#
// CommandManager.g.cs
namespace global::Files.App.Data
{
    internal partial class CommandManager
    {
        public IRichCommand NavigateBack { get; } = new ActionCommand(CommandCodes.NavigateBack, new NavigateBackAction());
...
    }

    internal enum CommandCodes
    {
        NavigateBack,
...
    }
}
```