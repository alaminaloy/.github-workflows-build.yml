# .github-workflows-build.yml
Application
name: Build Windows app
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '8.0.x' }
      - run: dotnet publish -c Release -r win-x86 --self-contained -p:PublishSingleFile=true -o dist/win-x86
      - run: dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -o dist/win-x64
      - uses: actions/upload-artifact@v4
        with: { name: XauusdTrendsIntel-win-x86, path: dist/win-x86 }
      - uses: actions/upload-artifact@v4
        with: { name: XauusdTrendsIntel-win-x64, path: dist/win-x64 }
