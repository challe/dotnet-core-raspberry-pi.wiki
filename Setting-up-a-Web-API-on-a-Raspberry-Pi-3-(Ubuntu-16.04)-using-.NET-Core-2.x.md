The steps using the 1.x compatible packages currently works!

## Using 1.x compatible packages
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

6. Update your `.csproj` so that it looks like this:  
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
where `<RuntimeFrameworkVersion>` is the version of the runtime that you installed on your Raspberry Pi in step 3.

8. Now you can do the following commands from the project root:  
   ```
   dotnet restore
   dotnet publish
   ```

9. Take all of the files that were created in the `bin/Debug/netcoreapp2.0/publish` and copy these files to where ever you feel like it on your Raspberry Pi.

10. Now, step into the directory where your DLL-files are located:  
   `cd /home/challe/dev/test`  
   Followed by  
   `/usr/bin/dotnet test.dll`  
   And you should see:  
   ```
Hosting environment: Production
Content root path: /home/challe/dev/test
Now listening on: http://localhost:5000
Application started. Press Ctrl+C to shut down.
```

11. I then followed the instructions here to setup nginx as a reverse proxy for Kestrel:  
https://docs.microsoft.com/en-us/aspnet/core/publishing/linuxproduction

## Using 2.x compatible packages (currently not working)

Please note that I am still having problems running this on my Raspberry Pi. I created an isse [here](https://github.com/dotnet/core-setup/issues/1632) where I'm asking for further help. These are all the steps I wrote down while trying to get this to work.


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

6. The template used by `dotnet new webapi` creates references to the 1.x version of the required packages in your `.csproj`-file. These needs to be changed to 2.x compatible versions (there is an open issue [here](https://github.com/dotnet/templating/issues/403) for updating the template). Update your `.csproj` so that it looks like this:  
   ```
   <Project Sdk="Microsoft.NET.Sdk.Web">
     <PropertyGroup>
       <TargetFramework>netcoreapp2.0</TargetFramework>
       <RuntimeFrameworkVersion>2.0.0-beta-001663-00</RuntimeFrameworkVersion>
     </PropertyGroup>

     <ItemGroup>
       <PackageReference Include="Microsoft.AspNetCore" Version="1.2.0-preview1-23656" />
       <PackageReference Include="Microsoft.AspNetCore.Mvc" Version="1.2.0-preview1-23656" />
       <PackageReference Include="Microsoft.Extensions.Logging.Debug" Version="1.2.0-preview1-23656" />
     </ItemGroup>
   </Project>
   ```  
where `<RuntimeFrameworkVersion>` is the version of the runtime that you installed on your Raspberry Pi in step 3.

7. If you would try to do a `dotnet restore` now, you would get an error message saying that it could not find the references. You have to manually add the feeds to your NuGet config file. Open your NuGet.Config (mine was located at `C:\Users\chall\AppData\Roaming\NuGet\NuGet.Config`). Add  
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

10. Now, step into the directory where your DLL-files are located:  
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

11. Visiting http://localhost:5000/api/values in the browser, locally on the Raspberry Pi, now gives me these errors.  
  I have created an issue [here](https://github.com/dotnet/core-setup/issues/1632):  
  ```
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
warn: Microsoft.AspNetCore.Server.Kestrel[0]
      Connection processing ended abnormally
System.MissingMethodException: Method not found: '!0 System.Span`1.get_Item(Int32)'.
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Infrastructure.MemoryPoolIteratorExtensions.GetKnownVersion(Span`1 span, String& knownVersion)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame.TakeStartLine(ReadableBuffer buffer, ReadCursor& consumed, ReadCursor& examined)
   at Microsoft.AspNetCore.Server.Kestrel.Internal.Http.Frame`1.<RequestProcessingAsync>d__2.MoveNext()
```

## Current problems
* The latest version I have tested of the package references is `1.2.0-preview1-23656`. From version `1.2.0-preview1-23666` and forward, I get an error when doing `dotnet run` on my Windows machine. I have created an issue for this problem [here](https://github.com/aspnet/Home/issues/1947)

* As mentioned in step 11, Kestrel is giving me an error when trying to access the API. I have created an issue for this problem [here](https://github.com/dotnet/core-setup/issues/1632)

## Past problems and solutions 
* I was stuck at step 10 for a long time. When I did `usr/bin/dotnet /home/challe/dev/test/test.dll` on my device, I got `Segmentation fault`. After updating the runtime on my Raspberry Pi from `2.0.0-beta-001518-00` to `2.0.0-beta-001663-00`, this error does no longer occurs.

* At step 10 I previosly also got the following error message:   
   ```
   Unhandled Exception: System.IO.FileNotFoundException: The configuration file 'appsettings.json' was not found and is not optional. The physical path is '/home/challe/appsettings.json'.
``` 
This was simply because I was standing in my home folder when trying to run the DLL using `usr/bin/dotnet /home/challe/dev/test/test.dll`. When I changed my current directory to the root of my application using `cd /home/challe/dev/test` first, followed by `usr/bin/dotnet test.dll`, this was no longer a problem. I don't know if this is a bug, or if it will become a problem later when I set up [Nginx to serve as a proxy](https://docs.microsoft.com/en-us/aspnet/core/publishing/linuxproduction)

* `A fatal error was encountered. The library 'libhostpolicy.so' required to execute the application was not found in '/test/'`. The mistake I made then was that I published the entire `bin/debug/netcoreapp2.0` folder (which does contain a dll-file) instead of the content of `bin/debug/netcoreapp2.0/publish/` (which also contains a dll-file with the same name). Trying to run the DLL then, gave me the error above.

## Links
[Publish to a Linux Production Environment](https://docs.microsoft.com/en-us/aspnet/core/publishing/linuxproduction)

[Latest version of Microsoft.AspNetCore](https://dotnet.myget.org/feed/aspnetcore-dev/package/nuget/Microsoft.AspNetCore)  
[Latest version of Microsoft.AspNetCore.Mvc](https://dotnet.myget.org/feed/aspnetcore-dev/package/nuget/Microsoft.AspNetCore.Mvc)  
[Latest version of Microsoft.Extensions.Logging.Debug](https://dotnet.myget.org/feed/aspnetcore-dev/package/nuget/Microsoft.Extensions.Logging.Debug)


