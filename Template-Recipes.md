Template Recipes are a powerful tool that allow you to reuse a single recipe file for multiple recipes rather than having to make many similar recipe files.

### Basics

In order to make a template recipe, you first need to insert template variable like `${this}` into any item id strings in your recipe; PackUp's template processor will go through and replace them with the desired values for each set of replacements:

```json5
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "aaa",
    "bbb"
  ],
  "key": {
    "a": {
      "item": "${mod}:${item}"
    },
    "b": {
      "tag": "${mod}:${tag}"
    }
  },
  "result": {
    "item": "minecraft:${item}",
    "count": 3
  }
```

Next, you need to define the `id` element, which is a string that preferably contains templates; PackUp uses this to define ids for generated recipes (it will use the namespace of the original).

```json5
  "id": "test_${item}",
```

Finally, you need to actually define the values to replace each template with. This is done by creating an array of objects, where each object contains all the values for each template. For the above example, these objects would contain values for `mod`, `item`, and `tag`.

```json5
  "replacements": [
    {
      "mod": "minecraft",
      "item": "clay_ball",
      "tag": "wool"
    },
    {
      "mod": "minecraft",
      "item": "coal",
      "tag": "wool"
    },
    {
      "mod": "minecraft",
      "item": "brick",
      "tag": "wool"
    },
    {
      "mod": "minecraft",
      "item": "diamond",
      "tag": "wool"
    }
  ]
```

Putting it all together, we have this.

```json5
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "aaa",
    "bbb"
  ],
  "key": {
    "a": {
      "item": "${mod}:${item}"
    },
    "b": {
      "tag": "${mod}:${tag}"
    }
  },
  "result": {
    "item": "minecraft:${item}",
    "count": 3
  },
  "id": "test_${item}",
  "replacements": [
    {
      "mod": "minecraft",
      "item": "clay_ball",
      "tag": "wool"
    },
    {
      "mod": "minecraft",
      "item": "coal",
      "tag": "wool"
    },
    {
      "mod": "minecraft",
      "item": "brick",
      "tag": "wool"
    },
    {
      "mod": "minecraft",
      "item": "diamond",
      "tag": "wool"
    }
  ]
}
```

