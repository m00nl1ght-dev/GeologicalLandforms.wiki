Geological Landforms provides some XML extension points that modders can use.

### `BiomeProperties`

Authors of custom biomes can add this `DefModExtension` to their `BiomeDef`s to control the following properties:
- Whether landforms are allowed to appear in the biome (it is also possible to disallow only specific landforms)
- Whether the biome can be part of biome transitions (it is also possible to disallow only specific transition biomes)
- Whether the biome should be treated as water-covered (use this for biomes that spawn in/on the ocean, like sea ice, islands, etc.)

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

  </li>
</modExtensions>
```


