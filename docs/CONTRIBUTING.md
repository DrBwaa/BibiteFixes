## Contributing

This modpack is a community effort. Good-faith contributions are entirely welcome.

If you'd like to help but you don't know what to work on, take a look at the open [GitHub Issues](https://github.com/DrBwaa/BibiteFixes/issues).

### Developing BibiteFixes

To build and develop this project locally:

- Clone the project
- Open `BibiteFixes.csproj` in your editor of choice and edit the HintPath for `BibitesAssembly.dll` to match wherever the library is located on your system (typically `<BibitesInstall>/The Bibites_Data/Managed/BibitesAssembly.dll`).
- Open a terminal and run `dotnet build`.
- Copy `bin/Debug/net48/BibiteFixes.dll` into `<BibitesInstall>/BepInEx/plugins`. A script to automate this step exists at `scripts/copy_to_install.sh`.

Submit all pull requests against the `dev` branch.

### Contribution Notes

Please do not use generative AI/LLMs/Agents to contribute to this project. 

Pull requests from robots will be closed.

The maintainers of this project reserve the right to reject and/or remove any contributions, for any reason.
