# AnimationTagsAPI

## AnimationAPI

The function below runs on the `animations` global

### `getTags()`

Returns all animation tags

**Returns:**

| Type                            | Description                        |
| ------------------------------- | ---------------------------------- |
| [AnimationTag](#animationtag)[] | A list of all tags (their objects) |

```lua
local tags = animations:getTags()
print(tags)

local exampleTag = tags.exampleTag -- Indexing tags gives you the tag object
print(exampleTag) -- Printing the tag prints a table of all animations with that tag
exampleTag:play() -- Running a method on the tag does so for all animations with the tag
```

---

## Animation

All functions in this category run on the animation itself.

### `getTags()`

Returns a table listing this animation's tags

**Returns:**

| Type  | Description                     |
| ----- | ------------------------------- |
| table | A list of this animation's tags |

```lua
local walkingTags = animations.model.walking:getTags()
print(walkingTags)
```

---

### `addTags()`

Adds tags to this animation, which can be used to determine which tags have an animation playing

Any single animation can be assigned to several tags

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type      | Description |
| ---- | --------- | ----------- |
| tags | string... | -           |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| Animation | Returns self for chaining |

```lua
animations.model.walking:addTags("Legs", "Walking", "Lower")
```

---

### `removeTags()`

Removes tags from this animation

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type      | Description |
| ---- | --------- | ----------- |
| tags | string... | -           |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| Animation | Returns self for chaining |

```lua
animations.model.walking:removeTags("Legs", "Walking", "Lower")
```

---

## AnimationTag

All functions below run on tag objects themselves. All examples assume the following `exampleTag` variable has been defined.

```lua
local tags = animations:getTags()
local exampleTag = tags.exampleTag
```

### `isPlaying()`

Get if any animation with this tag is playing

**Returns:**

| Type    | Description |
| ------- | ----------- |
| boolean | -           |

```lua
print(exampleTag:isPlaying())
```

---

### `getPlaying()`

Returns the animations with this tag that are currently playing

**Returns:**

| Type        | Description |
| ----------- | ----------- |
| Animation[] | -           |

```lua
print(exampleTag:getPlaying())
```

---

### `play()`

Starts or resumes all animations with this tag

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

```lua
exampleTag:play()
```

---

### `playing()`

Sets the playing state of all animations with this tag. Argument defaults to false

**Parameters:**

$\color{#FF0000}{*}$ required

| Name  | Type    | Description |
| ----- | ------- | ----------- |
| state | boolean | -           |

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

```lua
exampleTag:playing(true)
```

---

### `setPlaying()`

Sets the playing state of all animations with this tag. Argument defaults to false

**Parameters:**

$\color{#FF0000}{*}$ required

| Name  | Type    | Description |
| ----- | ------- | ----------- |
| state | boolean | -           |

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

```lua
exampleTag:setPlaying(true)
```

---

### `pause()`

Pauses all animations with this tag

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

```lua
exampleTag:pause()
```

---

### `stop()`

Stops all animations with this tag

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

```lua
exampleTag:stop()
```

---

### `restart()`

Restarts all animations with this tag from the beginning, even if it was currently paused or playing

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

```lua
exampleTag:restart()
```
