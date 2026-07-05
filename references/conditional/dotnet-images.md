# .NET Images

Use this reference for .NET SDK/runtime, ASP.NET, NuGet, and self-contained publishing.

## Baseline

- build with SDK image
- run with ASP.NET or runtime image
- copy project files before source for restore caching
- use explicit version tags
- run as non-root where supported

## Pattern

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.csproj ./
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /out --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /out ./
USER $APP_UID
ENTRYPOINT ["dotnet", "App.dll"]
```

## LLM Mistakes

- using SDK image as runtime
- running restore after broad copy only
- missing NuGet secret handling
- no runtime user strategy

