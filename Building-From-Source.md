To build Fenrus from source.

You need donet 6 SDK installed first

Then you can run the following command to build and publish to a "publish" subfolder

```
dotnet publish -c Release -o ./publish
```

This will produce a "publish" subdirectory.

You can then run Fenrus from this directory using the following command

```
dotnet Fenrus.dll
```

This will run Fenrus on the default port of 5000 for http and 5001 for https.  To use a different port you can use the command

```
dotnet Fenrus.dll --urls=http://*:3333
```
This will run Fenrus binding to all addreses on this host (what the * means) and on port 3333 using HTTP protocol