The console runner is invoked by a command in the form

```cmd
    NUNIT3-CONSOLE [inputfiles] [options]
```

where **inputfiles** is one or more assemblies or test projects of
a type that NUnit can process and **options** is zero or more options.
Input files and options may be mixed in any order.

## Input Files

The console program must always have an assembly or project specified.
Assemblies are specified by file name or path, which may be absolute or
relative. Relative paths are interpreted based on the current directory.

In addition to assemblies, you may specify any project type that is
understood by NUnit. Out of the box, this includes various
Visual Studio project types as well as NUnit (.nunit) test projects (see [NUnit Test Projects](xref:nunittestprojects) for a description of NUnit test projects).

If the NUnit V2 framework driver is installed, test assemblies may
be run based on any version of the NUnit framework beginning with 2.0.
Without the V2 driver, only version 3.0 and higher tests may be run.

## Options

| Option | Description |
| ------ | ----------- |
|`@FILE` | Specifies the name (or path) of a FILE containing additional command-line arguments to be interpolated at the point where the @FILE expression appears. Each line in the file represents a separate command-line argument.|
|`--test=FULLNAMES` | Comma-separated list of FULLNAMES of tests to run or explore. This option may be repeated. Note that this option is retained for backward compatibility. The --where option can now be used instead. |
|`--testlist=FILE` | The name (or path) of a FILE containing a list of tests to run or explore, one per line. |
|`--where=EXPRESSION` | An expression indicating which tests to run. It may specify test names, classes, methods, categories or properties comparing them to actual values with the operators ==, !=, =~ and !~. See [Test Selection Language](Test-Selection-Language.md) for a full description of the syntax. |
|`--testparam:PARAMETER, --tp:PARAMETER` | A test PARAMETER specified in the form NAME=VALUE for consumption by tests. Multiple parameters must be specified separated using a `--testparam` or `--tp` option for each. |
|`--params=PARAMETER, --p=PARAMETER` | (**NOTE:** _this is deprecated and will be removed in a future release. Please use --testparam instead_.) A test PARAMETER specified in the form NAME=VALUE for consumption by tests. Multiple parameters may be specified, separated by semicolons or by repeating the --params option multiple times. Case-sensitive. |
|`--config=NAME` | NAME of a project configuration to load (e.g.: Debug). |
|`--agents=NUMBER` | NUMBER of agents that may be allowed to run simultaneously assuming you are not running inprocess. If not specified, all agent processes run tests at the same time, whatever the number of assemblies. This setting is used to control running your assemblies in parallel. |
