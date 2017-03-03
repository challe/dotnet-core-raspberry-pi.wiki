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

6. Update your `.csproj` so that it looks like this:  
   ```
   <Project Sdk="Microsoft.NET.Sdk.Web">
     <PropertyGroup>
       <TargetFramework>netcoreapp2.0</TargetFramework>
       <RuntimeFrameworkVersion>2.0.0-beta-001518-00</RuntimeFrameworkVersion>
       <ServerGarbageCollection>true</ServerGarbageCollection>
     </PropertyGroup>

     <ItemGroup>
       <PackageReference Include="Microsoft.AspNetCore" Version="1.2.0-preview1-23656" />
       <PackageReference Include="Microsoft.AspNetCore.Mvc" Version="1.2.0-preview1-23656" />
       <PackageReference Include="Microsoft.Extensions.Logging.Debug" Version="1.2.0-preview1-23656" />
     </ItemGroup>
   </Project>
   ```  
where `<RuntimeFrameworkVersion>` is the version of the runtime that you installed on your Raspberry Pi in step 3. If you would try to do a `dotnet restore` now, you would get an error message saying that it could not find the references. You have to manually add the feeds to your NuGet config file.

7. Open your NuGet.Config. Mine was located at `C:\Users\chall\AppData\Roaming\NuGet\NuGet.Config`. Add  
   ```
   <add key="aspnetcore-dev" value="https://dotnet.myget.org/F/aspnetcore-dev/api/v3/index.json" />
   <add key="dotnet-core" value="https://dotnet.myget.org/F/dotnet-core/api/v3/index.json" />
   <add key="dotnet-corefxlab" value="https://dotnet.myget.org/F/dotnet-corefxlab/api/v3/index.json" />
   ```  
to `<packageSources>`

8. Now you can do the following commands from the project root:  
   ```
   dotnet restore
   dotnet publish
   ```

9. Take all of the files that were created in the `bin/Debug/netcoreapp2.0/publish` and copy these files to where ever you feel like it on your Raspberry Pi.

10. When I now do `usr/bin/dotnet /home/challe/dev/test/test.dll.` on my device, I get `Segmentation fault`.

So, I'm basically stuck here at the moment.

# Notes
The latest version I have tested of the package references is `1.2.0-preview1-23656`. From version `1.2.0-preview1-23666` and forward, you get an error when doing `dotnet run`. I have created an issue for this problem [here](https://github.com/dotnet/cli/issues/5910)