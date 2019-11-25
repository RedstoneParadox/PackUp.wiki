### Documentation

JSON brewing recipes - type `"packup:brewing"` - consist of three components: `input`, `ingredient`, and `output`; setting the brewing time is not available right now.

`input`, `ingredient`, and `output` are each objects containing one of the following key-value pairs:

`"item"`: An item ID.
`"tag"`: A tag ID (ingredient and input only).
`"potion"`: A potion ID (input and output only).

Note that if both the input and output are of type `"potion"`, then if the input potion is splash or lingering, the output potion will also be splash or lingering.

### Examples

```json5
{
  "type": "packup:brewing",
  "input": {
    "item": "minecraft:diamond"
  },
  "ingredient": {
    "tag": "minecraft:wool"
  },
  "output": {
    "item": "minecraft:dirt"
  }
}
```


```json5
{
  "type": "packup:brewing",
  "input": {
    "potion": "minecraft:thick"
  },
  "ingredient": {
    "item": "minecraft:golden_apple"
  },
  "output": {
    "potion": "minecraft:regeneration"
  }
}
```