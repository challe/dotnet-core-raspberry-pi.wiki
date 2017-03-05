This script assumes that you installed your .Net Core runtime in `/usr/share/dotnet/`. It first takes the currently installed version and copies it to a separate folder in the path set at line 2.

```
#!/bin/bash
previousFolder="/home/challe/previous-dotnet-versions"
current=$( ls /usr/share/dotnet/shared/Microsoft.NETCore.App | head -1 )
sudo mkdir -m 777 -p $previousFolder/$current
sudo rsync -av /usr/share/dotnet/ $previousFolder/$current
sudo rm -rfv /usr/share/dotnet/*
sudo wget https://dotnetcli.blob.core.windows.net/dotnet/master/Binaries/Latest/dotnet-ubuntu.16.04-arm.latest.tar.gz
sudo tar -xvf dotnet-ubuntu.16.04-arm.latest.tar.gz -C /usr/share/dotnet/
```