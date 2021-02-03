# Enable line numbers in stack traces

Line numbers in mod assemblies for kingmaker can be enabled with the following steps:
* Build assemblies with portable debugging symbols
* Download the [dnSpy debug mono runtime](https://github.com/spacehamster/dnSpy-Unity-mono/releases/tag/2018.4.10)
* Replace `C:\Program Files (x86)\Steam\steamapps\common\Pathfinder Kingmaker\MonoBleedingEdge\EmbedRuntime\mono-2.0-bdwgc.dll` with the dnspy debug run `mono-2.0-bdwgc.dll`