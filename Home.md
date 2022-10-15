Geological Landforms provides XML extension points that modders can use.

## BiomeProperties

Authors of biomes can add this `DefModExtension` to their `BiomeDef` to control the following properties:
- Whether landforms are allowed to appear in the biome (it is also possible to disallow only specific landforms)
- Whether the biome can be part of biome transitions (it is also possible to disallow only specific transition biomes)
- Whether the biome should be treated as water-covered (biomes that spawn in/on the ocean, like sea ice, islands, etc.)
- Which terrain should be placed at the edges of mountains (vanilla default is Gravel)
- Which terrain should be placed on beaches (vanilla default is Sand)

Example usage:
```xml
<modExtensions>
  <li Class="GeologicalLandforms.BiomeProperties" MayRequire="m00nl1ght.GeologicalLandforms">

    <allowLandforms>true</allowLandforms>
    <allowBiomeTransitions>true</allowBiomeTransitions>

    <disallowedLandforms>
      <li>Lake</li>
      <li>DryLake</li>
    </disallowedLandforms>

    <disallowedBiomeTransitions>
      <li>SeaIce</li>
    </disallowedBiomeTransitions>

    <isWaterCovered>false</isWaterCovered>

    <beachTerrain>RichSoil</beachTerrain>
    <gravelTerrain>Soil</gravelTerrain>

  </li>
</modExtensions>
```


