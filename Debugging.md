# Enable line numbers in stack traces

Line numbers in mod assemblies for kingmaker can be enabled with the following steps:
* Build assemblies with portable debugging symbols
* Download the [dnSpy debug mono runtime](https://github.com/spacehamster/dnSpy-Unity-mono/releases/tag/2018.4.10)
* Replace `C:\Program Files (x86)\Steam\steamapps\common\Pathfinder Kingmaker\MonoBleedingEdge\EmbedRuntime\mono-2.0-bdwgc.dll` with the dnspy debug `mono-2.0-bdwgc.dll`

# Dumping patched functions to file

Functions patched with harmony can be dumped to a file for inspection with a decompiler. This is especially handy for checking that transpilers are applied correctly. This is done by setting environment variables as follows:
```csharp
Environment.SetEnvironmentVariable("MONOMOD_DMD_TYPE", "cecil");
Environment.SetEnvironmentVariable("MONOMOD_DMD_DUMP", "./mmdump");
harmony.PatchAll();
Environment.SetEnvironmentVariable("MONOMOD_DMD_DUMP", "");
```

