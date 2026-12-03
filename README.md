# TgMtProto

Shared MTProto transport for [TgOfficialAdapter](https://github.com/ShirokaProject/TgOfficialAdapter)
and [TgUserAdapter](https://github.com/ShirokaProject/TgUserAdapter). It contains
the WTelegram connection, session and peer storage, update and media handling,
and ShiroBot Telegram Model services.

Each adapter pins a commit of this repository as a Git submodule and bundles
the library into its own adapter DLL. `Directory.Packages.props` defines
the ShiroBot SDK and WTelegram versions used by both adapters.

Build with the .NET 11 SDK:

```sh
dotnet build TgMtProto.csproj -c Release
```

Licensed under [GPL-3.0](LICENSE).
