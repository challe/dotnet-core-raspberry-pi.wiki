Please note that I am still having problems running this on my Raspberry Pi. There is currently a discussion going on over [here](https://github.com/dotnet/cli/issues/5868) where I'm asking for further help. These are all the steps I wrote down while trying to get this to work.

1. Download Ubuntu Mate 16.04 from https://ubuntu-mate.org/raspberry-pi/

2. Install all of the [required libraries](https://github.com/dotnet/core/blob/master/Documentation/prereqs.md) for .NET Core:  
   `sudo apt-get install libunwind8 libunwind8-dev gettext libicu-dev liblttng-ust-dev libcurl4-openssl-dev libssl-dev uuid-dev unzip`

3. Download .NET Core for [Ubuntu 16.04 arm 32](https://github.com/dotnet/core-setup). 
You can simply do:  
   ```
   wget https://dotnetcli.blob.core.windows.net/dotnet/master/Binaries/Latest/dotnet-ubuntu.16.04-arm.latest.tar.gz
   sudo mkdir -p /usr/share/dotnet
   sudo tar -xvf dotnet-ubuntu.16.04-arm.latest.tar.gz -C /usr/share/dotnet/
   sudo ln -sf /usr/share/dotnet/dotnet /usr/bin/dotnet
   ```

4. Download the latest 2.x .NET Core SDK for Windows  
https://dotnetcli.blob.core.windows.net/dotnet/Sdk/master/dotnet-dev-win-x64.latest.exe

5. Create a project using `dotnet new webapi`

6. Update your `.csproj` so that the `<PropertyGroup>` looks like this:  
   ```
   <PropertyGroup>
     <TargetFramework>netcoreapp2.0</TargetFramework>
     <RuntimeFrameworkVersion>2.0.0-beta-001509-00</RuntimeFrameworkVersion>
   </PropertyGroup>
   ```  
where `<RuntimeFrameworkVersion>` is the version of the SDK that you installed in step 4. I found my version by looking at the folder name in `C:\Program Files\dotnet\shared\Microsoft.NETCore.App`.

7. In this `.csproj`-file, the package references created by the template are for the 1.x version of the SDK. These needs to be changed to:  
   ```
   <ItemGroup>
     <PackageReference Include="Microsoft.AspNetCore" Version="1.2.0-preview1-23668" />
     <PackageReference Include="Microsoft.AspNetCore.Mvc" Version="1.2.0-preview1-23668" />
     <PackageReference Include="Microsoft.Extensions.Logging.Debug" Version="1.2.0-preview1-23668" />
   </ItemGroup>
   ```  
If you would try to do a `dotnet restore` now, you would get an error message saying that it could not find the references. You have to manually add the feeds to your NuGet config file.

8. Open your NuGet.Config. Mine was located at `C:\Users\chall\AppData\Roaming\NuGet\NuGet.Config`. Add  
   ```
   <add key="aspnetcore-dev" value="https://dotnet.myget.org/F/aspnetcore-dev/api/v3/index.json" />
   <add key="dotnet-core" value="https://dotnet.myget.org/F/dotnet-core/api/v3/index.json" />
   ```  
to `<packageSources>`

9. Now you can do the following commands from the project root:  
   ```
   dotnet restore
   dotnet publish
   ```

10. Take all of the files that were created in the `bin/Debug/netcoreapp2.0/publish` and copy these files to where ever you feel like it on your Raspberry Pi.

11. Now, on your device, edit the `runtimeconfig.json` in the project root, so that it looks like this:  
    ```
    {
      "runtimeOptions": {
        "framework": {
          "name": "Microsoft.NETCore.App",
          "version": "2.0.0-beta-001518-00"
        },
        "configProperties": {
          "System.GC.Server": true
        }
      }
    }
    ```
Where `runtimeOptions.framework.version` is the version of the runtime that you installed in step 3.

12. When I now do `usr/bin/dotnet /home/challe/dev/test/test.dll.` on my device, I get `Segmentation fault`.

So, I'm basically stuck here at the moment.