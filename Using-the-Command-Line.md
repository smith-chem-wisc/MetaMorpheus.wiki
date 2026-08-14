Use the --help argument to get a list of arguments. 

For example, on Windows:

`CMD.exe --help`

On Linux/OSX:

`dotnet CMD.dll --help`

The command-line arguments are:

`-d` - The protein databases (.fasta, .xml, .fasta.gz, .xml.gz file formats are supported)

`-s` - The spectra files (.mzML, .mgf and Thermo .raw are supported on Linux/macOS/Windows)

`-t` - The task .toml files(i.e., a file containing MetaMorpheus's search settings)

`-o` - The output folder (optional; a folder will automatically be generated in your spectra file's directory with the date and time as the name)

`-v` - Runs a small test search using a database and yeast data file included with the MetaMorpheus installation (called the "microvignette")

`-g` - Generates default .toml files that you can modify. The output directory (`-o`) must be specified when using this parameter

The `-d`, `-t` and `-s` arguments are required.

## Windows
To use MetaMorpheus command-line version, run the "CMD.exe" program with command-line arguments. 

Preferably, when specifying a filepath, use the absolute file path inside of quotes.

**Example:**

`CMD.exe -d "C:\MyFolder\myDatabase.fasta" -t "\home\myfolder\myTask1.toml" "\home\myfolder\myTask2.toml" -s "C:\MyFolder\mySpectraFile.mzML"`

## Linux
MetaMorpheus runs on Linux via .NET. The current version requires the [.NET 10 runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0); the command-line version needs only the Runtime, not the SDK. 

You can run the .NET Core version of MetaMorpheus with the "dotnet CMD.dll" command. Thermo .raw files can be searched directly on Linux, so no conversion is needed; if you would rather work in an open format, you can still [convert](https://github.com/smith-chem-wisc/FlashLFQ/wiki/Converting-spectral-data-files-with-MSConvert) them to .mzML first.

**Example:**

`dotnet CMD.dll -d "\home\myfolder\mydatabase.fasta" -t "\home\myfolder\myTask1.toml" "\home\myfolder\myTask2.toml" -s "\home\mySpectraFile.mzML"`