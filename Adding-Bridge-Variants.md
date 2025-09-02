Abridged comes with a data-driven system for adding bridge variants, known as _bridge configs_.

Bridge configs are stored in the `abridged/bring_config` folder of the data/(namespace) folder. This means that a bridge config with the identifier `foo:bar` is stored in `data/foo/abridged/bring_config/bar.json`.

You can view the built-in configs [here](https://github.com/Apollounknowndev/abridged/tree/main/src/common/main/resources/data/abridged/abridged/bridge_config).

---

```json
{
  "condition": {
    "type": "lithostitched:sample_noise_router",
    "target": "erosion",
    "min_inclusive": -0.1,
    "max_inclusive": 0.5
  },
  "height": [
    64,
    68
  ],
  "max_height_difference": 3,
  "segments": [2,3],
  "base_template": [
    "abridged:stone/base",
    "abridged:stone/base_decayed1"
  ],
  "edge_template": "abridged:stone/edge",
  "processors": "abridged:stone",
  "extensions": [
    {
      "blocks": [
        "minecraft:stone_bricks",
        "minecraft:cracked_stone_bricks"
      ],
      "extended_state": {
        "type": "minecraft:simple_state_provider",
        "state": {
          "Name": "minecraft:stone_bricks"
        }
      }
    }
  ]
}
```

- `condition`: A [Lithostitched placement condition](https://github.com/Apollounknowndev/lithostitched/wiki/Placement-Conditions) that must pass for the bridge to be selectable. For the vanilla bridge configs, this is usually a check of the `erosion` noise router value and the nearby biomes.
- `height`: The allowed starting height of the bridge, as an integer range (e.g. `64`, `[64,96]`, `{"min_inclusive":64,"max_inclusive":96}`).
- `segments`: The allowed number of segments, as an integer range with a min of 2 and max of 12.
- `max_height_difference`: The max allowed difference in bridge end heightmap heights, as an integer.
- `base_template`: The id for the structure template(s) to use as middle pieces. Can either be a single string id or a list of string ids.
- `edge_template`: The id for the structure template(s) to use as end pieces. Same configuration options as `base_template`.
- `processors`: A [processor list](https://minecraft.wiki/w/Processor_list) to apply to the bridge pieces.
- `extensions`: A list of block extensions. Block extensions extend the lowest blocks in the bridge to the ground.
  - `blocks`: The blocks the bridge extension targets. A block, list of blocks, or hash-prefixed block tag.
  - `extended_state`: A block state provider for how the bridge extension should generate to the ground.