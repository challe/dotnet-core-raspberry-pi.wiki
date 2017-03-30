2017-03-09: This currently works using both 1.x compatible packages and 2.x compatible packages! I have done the most testing using the 1.x compatible packages.

## Shared steps for both 1.x and 2.x compatible packages
1. Download Ubuntu Mate 16.04 from https://ubuntu-mate.org/raspberry-pi/ and install it on your Raspberry Pi.

2. Install all of the [required libraries](https://github.com/dotnet/core/blob/master/Documentation/prereqs.md) for .NET Core:  
   `sudo apt-get install libunwind8 libunwind8-dev gettext libicu-dev liblttng-ust-dev libcurl4-openssl-dev libssl-dev uuid-dev unzip`

3. Download .NET Core for [Ubuntu 16.04 arm 32](https://github.com/dotnet/core-setup). 
You should be able to do:  
   ```
   wget https://dotnetcli.blob.core.windows.net/dotnet/master/Binaries/Latest/dotnet-ubuntu.16.04-arm.latest.tar.gz
   sudo mkdir -p /usr/share/dotnet
   sudo tar -xvf dotnet-ubuntu.16.04-arm.latest.tar.gz -C /usr/share/dotnet/
   sudo ln -sf /usr/share/dotnet/dotnet /usr/bin/dotnet
   ```

4. Download the latest 2.x [.NET Core SDK](https://github.com/dotnet/cli#installers-and-binaries)

5. Create a project using `dotnet new webapi`

## Using 1.x compatible packages
1. Update your `.csproj` so that it looks like this:  
   ```
   <Project Sdk="Microsoft.NET.Sdk.Web">
      <PropertyGroup>
         <TargetFramework>netcoreapp2.0</TargetFramework>
         <RuntimeFrameworkVersion>2.0.0-beta-001663-00</RuntimeFrameworkVersion>
      </PropertyGroup>

      <ItemGroup>
         <Folder Include="wwwroot\" />
      </ItemGroup>
   
      <ItemGroup>
         <PackageReference Include="Microsoft.AspNetCore" Version="1.0.3" />
         <PackageReference Include="Microsoft.AspNetCore.Mvc" Version="1.0.2" />
         <PackageReference Include="Microsoft.Extensions.Logging.Debug" Version="1.0.1" />
      </ItemGroup>
   </Project>
   ```  
where `<RuntimeFrameworkVersion>` is the version of the runtime that you installed on your Raspberry Pi in step 3 above.

## Using 2.x compatible packages
1. Update 2017-03-30! In the issue [here](https://github.com/challe/dotnet-core-raspberry-pi/issues/2), nicolasr75 said:   
   > "the current dotnet webapi template seems to reference packages of version 1.2.0.* now, so I did not have to change anything. The runtime I installed was 2.0.0-beta-001861-00

   If this is also the case for you, you can skip step 1 and 2. Below is my original instructions for when I made this work:   

   The template used by `dotnet new webapi` creates references to the 1.x version of the required packages in your `.csproj`-file. These needs to be changed to 2.x compatible versions (there is an open issue [here](https://github.com/dotnet/templating/issues/403) for updating the template). Update your `.csproj` so that it looks like this:  
   ```
   <Project Sdk="Microsoft.NET.Sdk.Web">
     <PropertyGroup>
       <TargetFramework>netcoreapp2.0</TargetFramework>
       <RuntimeFrameworkVersion>2.0.0-beta-001671-00</RuntimeFrameworkVersion>
     </PropertyGroup>

     <ItemGroup>
       <PackageReference Include="Microsoft.AspNetCore" Version="1.2.0-preview1-23803" />
       <PackageReference Include="Microsoft.AspNetCore.Mvc" Version="1.2.0-preview1-23803" />
       <PackageReference Include="Microsoft.Extensions.Logging.Debug" Version="1.2.0-preview1-23803" />
     </ItemGroup>
   </Project>
   ```  
where `<RuntimeFrameworkVersion>` is the version of the runtime that you installed on your Raspberry Pi in step 3.

2. If you would try to do a `dotnet restore` now, you would get an error message saying that it could not find the references. You have to manually add the feeds to your NuGet config file. Open your NuGet.Config (mine was located at `C:\Users\chall\AppData\Roaming\NuGet\NuGet.Config`). Add  
   ```
   <add key="aspnetcore-dev" value="https://dotnet.myget.org/F/aspnetcore-dev/api/v3/index.json" />
   <add key="dotnet-core" value="https://dotnet.myget.org/F/dotnet-core/api/v3/index.json" />
   <add key="dotnet-corefxlab" value="https://dotnet.myget.org/F/dotnet-corefxlab/api/v3/index.json" />
   <add key="aspnetcore-ci-dev" value="https://dotnet.myget.org/F/aspnetcore-ci-dev/api/v3/index.json" />
   ```  
to `<packageSources>`

## Shared steps for both 1.x and 2.x compatible packages
1. Now you can do the following commands from the project root:  
   ```
   dotnet restore
   dotnet publish
   ```

2. Take all of the files that were created in the `bin/Debug/netcoreapp2.0/publish` and copy these files to where ever you feel like it on your Raspberry Pi.

3. Now, step into the directory where your DLL-files are located:  
`cd /home/challe/dev/test`  
Followed by  
`dotnet test.dll`  
And you should see:  
   ```
   Hosting environment: Production
   Content root path: /home/challe/dev/test
   Now listening on: http://localhost:5000
   Application started. Press Ctrl+C to shut down.
   ```

4. I then followed the instructions here to setup nginx as a reverse proxy for Kestrel:  
https://docs.microsoft.com/en-us/aspnet/core/publishing/linuxproduction

## Past problems 
* Nicolasr75 has reported that he previously had issues doing `dotnet run`   
   > This gave me an exception that the entry point lv_loop_size was not found in libuv. I checked my version of libuv and it was 0.10.0! I ran apt-get again but it always grabbed this version. I then downloaded the newest version from there web site and compiled it manually. After that it worked. Maybe others experience the same issue. I tested on a Raspberry PI 3 with Ubuntu 16.04 and Mate desktop.

* I was stuck at trying to run my API using `usr/bin/dotnet /home/challe/dev/test/test.dll` on my Raspberry Pi. I got `Segmentation fault`. After updating the runtime on my Raspberry Pi from `2.0.0-beta-001518-00` to `2.0.0-beta-001663-00`, this error does no longer occurs.

* Using the 2.x compatible versions, I previously got an error when doing `dotnet run` on my Windows machine. I created an issue for this problem [here](https://github.com/aspnet/Home/issues/1947). 2017-03-09: It seems to be working fine now using the absolute latest version from the aspnetcore-ci-dev feed.

* Kestrel previously gave me an error when trying to access the API (after step 10 using the 2.x packages). I created an issue for this problem [here](https://github.com/dotnet/core-setup/issues/1632).

* `A fatal error was encountered. The library 'libhostpolicy.so' required to execute the application was not found in '/test/'`. The mistake I made then was that I published the entire `bin/debug/netcoreapp2.0` folder (which does contain a dll-file) instead of the content of `bin/debug/netcoreapp2.0/publish/` (which also contains a dll-file with the same name). Trying to run the DLL then, gave me the error above.

## Links
[Publish to a Linux Production Environment](https://docs.microsoft.com/en-us/aspnet/core/publishing/linuxproduction)

[Latest version of Microsoft.AspNetCore](https://dotnet.myget.org/feed/aspnetcore-dev/package/nuget/Microsoft.AspNetCore)  
[Latest version of Microsoft.AspNetCore.Mvc](https://dotnet.myget.org/feed/aspnetcore-dev/package/nuget/Microsoft.AspNetCore.Mvc)  
[Latest version of Microsoft.Extensions.Logging.Debug](https://dotnet.myget.org/feed/aspnetcore-dev/package/nuget/Microsoft.Extensions.Logging.Debug)

https://dotnet.myget.org/feed/aspnetcore-ci-dev/package/nuget/Microsoft.AspNetCore

