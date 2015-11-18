```
asar pack ./ ./credo.asar

electron-packager ./ credo --platform=darwin --arch=x64 --version=0.30.0 --icon=credo.icns
```