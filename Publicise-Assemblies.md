Publicizing assemblies can allow you to access private types and members without using reflection.

* Install the [NuGet Package](https://www.nuget.org/packages/Aze.Publicise.MSBuild.Task/1.0.0).
* Open the project's .csproj file and add
```xml
  <PropertyGroup>
    <KingmakerInstallDir Condition=" '$(KingmakerInstallDir)' == '' ">C:\Program Files (x86)\Steam\steamapps\common\Pathfinder Kingmaker</KingmakerInstallDir>
  </PropertyGroup>
  <Target Name="Publicise" AfterTargets="Clean">
    <ItemGroup>
      <PubliciseInputAssemblies Include="$(KingmakerInstallDir)\Kingmaker_Data\Managed\Assembly-CSharp.dll" />
    </ItemGroup>
    <Publicise InputAssemblies="@(PubliciseInputAssemblies)" OutputPath="$(SolutionDir)lib/" PubliciseCompilerGenerated="true" />
  </Target>
```
* Ensure Unsafe Code is enabled. If it is not enabled, runtime access violations will be encountered in certain situations.
* Reference the publicized Assembly-CSharp
```xml
  <Reference Include="Assembly-CSharp">
      <HintPath>$(SolutionDir)lib\Assembly-CSharp_public.dll</HintPath>
      <Private>False</Private>
  </Reference>
```