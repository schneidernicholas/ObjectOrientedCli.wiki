# Getting Started
## Installing
1. Download the latest release from the [releases](https://github.com/schneidernicholas/ObjectOrientedCli/releases).
2. Add the NuGet package to your Visual Studio solution.
    - This can be done by adding a local folder with the `.nuget` file as a NuGet repository. See the [Microsoft Documentation](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-visual-studio#package-sources).
## Creating a Command Processor & Registering Commands
Example `Program.cs`:
```c#
using CLI;

// Setup the command processor
var commandProcessor = new CommandProcessor(args, "Command line interface for GitHub.");

// Prepare available commands for the command processor
var commands = new List<Command>()
{
    new GitHub.Commands.Search()
};

// Register and run commands
commandProcessor.Register(commands);
commandProcessor.Execute();
```
## Creating a Simple Command
```c#
using System.CommandLine;
using System.Diagnostics;

namespace GitHub.Commands
{
    public class Issue : CLI.Command
    {
        public override string Name => "search";

        public override string Description => $"Searches the configured GitHub repositories with the provided term.";
        
        public override string Author => "Nicholas Schneider";

        public override string Version => "1.0";

        private Argument _searchTermArg = new Argument<string>("term", "Term to search on GitHub.");

        public override List<Argument> Arguments => new List<Argument>
        {
            _searchTermArg
        };

        protected override void InternalExecute()
        {
            var searchTerm = (string)Parse(_searchTermArg);

            // Do something with search term...
        }
    }
}
```
## It's that Easy
Now the compiled program is a CLI with argument validation, help, and even suggestions for incorrectly typed commands.
```sh
nicholas@Davinci % ./github
Required command was not provided.

Description:
  Command line interface for GitHub.

Usage:
  GitHub [command] [options]

Options:
  --version       Show version information
  -?, -h, --help  Show help and usage information

Commands:
  search <term>    Searches the configured GitHub repositories with the 
                   provided term.
```
