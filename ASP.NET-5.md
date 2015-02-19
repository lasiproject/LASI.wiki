Currently, a version of the LASI Web Client App is being developed to target the new ASP.NET 5.0 runtime. To work on this Web Client install the K runtime as described here: 
[https://github.com/aspnet/Home/wiki/version-manager](https://github.com/aspnet/Home/wiki/version-manager)

The default runtime may be set to x86 and or may be set to use the CoreCLR, neither of which will not work with LASI. 
To ensure you have the correct defaults, execute the following from your command prompt / terminal:
```bash
kvm upgrade -Amd64 -r CLR -p
```
Then execute:
```bash
kvm list
```
One of the lines should look like the following:
```bash
  *    1.0.0-beta2 CLR     amd64        C:\Users\Aluan\.kre\packages default
```