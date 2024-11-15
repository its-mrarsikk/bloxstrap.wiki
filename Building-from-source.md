# Building from source
You can build this fork from source to make your own changes or for any other reason.
## Prerequisites
1. You need the [.NET CLI](https://dotnet.microsoft.com/en-us/download) to build and publish the application.
2. It is recommended to have [Git](https://git-scm.com/downloads) installed on your system for convenience.
## Instructions
1. Clone the repository.
    
    It's recommended to use Windows to build Bloxstrap.
    ```bash
    cd <directory you want to put the files in>
    git clone -b main https://github.com/its-mrarsikk/bloxstrap.git
    cd bloxstrap
    ```
    You will now have all the files in the `main` branch.
2. Use `dotnet publish`.
    
    Run the following command:
    ```bash
    dotnet publish -p:PublishSingleFile=true -p:CommitHash=<commit hash> -p:CommitRef=<commit ref> -p:BaseVersion=<base version> -p:IsReleaseBuild=false -r win-x64 -c Release --self-contained false .\Bloxstrap\Bloxstrap.csproj
    ```
    - Replace `<commit hash>` and `<commit ref>` with their actual values, which can be obtained with `git rev-parse HEAD` and `git symbolic-ref --short HEAD` respectively. If you don't want them in the final build, omit the `-p` statements or use placeholder values.
    - Replace `<base version>` with the base version of Bloxstrap you're building with. This is important to set to the actual value, as an incorrect one may throw off some checks.
    - You can also adjust `PublishSingleFile` to control whether the output will be a single EXE, and `IsReleaseBuild` to control whether the app will think it's a release build.

    <!-- Then, replace `<commit hash>` and `<commit ref>` with their actual values, which can be obtained with `git rev-parse HEAD` and `git symbolic-ref --short HEAD` respectively. If you don't want them in the final build, you can omit the `-p` statements entirely or put a placeholder value in them..
    You can adjust the `PublishSingleFile`, `BaseVersion` and `IsReleaseBuild` to change whether the output will be a single file, the version of Bloxstrap the build will think it's based on, and whether the build should think it's a release build. I recommend putting the actual version of Bloxstrap as the base version, as an incorrect one can throw off some checks. -->

3. Run the application

    Change your directory to `Bloxstrap\bin\Release\net6.0-windows\win-x64\publish` (assuming you're in the root folder of the repo). You should see Bloxstrap.exe, PDB files and licenses. Run the .exe.