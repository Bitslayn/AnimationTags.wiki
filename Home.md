<!-- REGION AnimationTagsAPI -->

# AnimationTagsAPI

> [!IMPORTANT]
> This wiki expects that you read everything thoroughly. There's a high chance that what you're looking for is already documented in the wiki.

> [!WARNING]
> This library requires that it be required in every script that uses its functions.
> ```lua
> require("AnimationTags")
> ```

<details><summary><strong>Guide: Assigning Tags</strong></summary><br/>

Animations can be given tags by this API, which allows you to see if any animations with that tag are playing, and play/pause/stop all animations of a given tag.

To begin, we first need to assign tags to the animations.

```lua
require("AnimationTags") -- Require is needed before using any of this API's custom functions

animations.model.swing:addTags("Arms", "Right Arm")
animations.model.place:addTags("Arms", "Right Arm")
animations.model.punch:addTags("Arms", "Right Arm")
```

Animation tags can be managed by adding onto and removing the tags. Tags are global meaning all scripts can see and manage all tags an animation is given.

```lua
animations.model.punch:removeTags("Right Arm"):addTags("Left Arm")
```

The resulting tags for the example's animation would be Arms and Left Arm

---

</details>
<details><summary><strong>Guide: Using Tags</strong></summary><br/>

Tags themselves are objects which store all animations with the tag. This is how you'll check if any animations are playing and manage animations with that tag.

It is recommended to run `animations:getTags()` right before you use it in a loop. If you're trying to check multiple tags, you can store the return of this function in a variable.

```lua
local tags = animations:getTags()
tags.Arms:stop() -- Stops all animations with the Arms tag
```

```lua
function events.tick()
  local tags = animations:getTags()
  if tags.Arms:isPlaying() then
    sounds:playSound("minecraft:block.note_block.bit", player:getPos())
  end
  if tags["Right Arm"]:isPlaying() then
    printTable(tags["Right Arm"]:getPlaying()) -- Print a table containing the currently playing animations with the Right Arm tag
  end
end
```

---

</details>

<!-- REGION AnimationAPI -->

## AnimationAPI

Figura's internal AnimationAPI class. AnimationTagsAPI adds new functions to it.

This is accessed using the `animations` global.

```lua
animations:getTags()
```

<!-- REGION getTags -->

<details><summary><strong>getTags()</strong></summary><br/>

Not to be confused with [Animation](#animation) getTags.

Returns all animation tags.

Tags can be indexed to access the tag object. Indexing a tag object in a loop or with a print results in a table with just animations associated with that tag.

```lua
local tags = animations:getTags()
printTable(tags.exampleTag) -- Table of animations
```

Running a method on the tag does so for all animations with the tag.

```lua
local tags = animations:getTags()
tags.exampleTag:play()
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
getTags()
```

**Returns:**

| Type                            | Description                        |
| ------------------------------- | ---------------------------------- |
| [AnimationTag[]](#animationtag) | A list of all tags (their objects) |

</details>

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION Animation -->

## Animation

Figura's internal Animation objects. AnimationTagsAPI adds new functions to them.

This is accessed by indexing an animation.

```lua
animations.model.exampleAnimation:addTags()
```

<!-- REGION getTags -->

<details><summary><strong>getTags()</strong></summary><br/>

Not to be confused with [AnimationAPI](#animationapi) getTags.

Returns a table listing this animation's tags

```lua
printTable(animations.model.exampleAnimation:getTags()) -- Table of tag strings
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
getTags()
```

**Returns:**

| Type  | Description                     |
| ----- | ------------------------------- |
| table | A list of this animation's tags |

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION addTags -->

<details><summary><strong>addTags()</strong></summary><br/>

Adds tags to this animation, which can be used to determine which tags have an animation playing

Any single animation can be assigned to several tags

```lua
animations.model.exampleAnimation:addTags("Example", "Player Animations")
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
addTags(...)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type      | Description | Default |
| ---- | --------- | ----------- | ------- |
| tags | string... | -           | -       |

**Returns:**

| Type                    | Description               |
| ----------------------- | ------------------------- |
| [Animation](#animation) | Returns self for chaining |

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION removeTags -->

<details><summary><strong>removeTags()</strong></summary><br/>

Removes tags from this animation

```lua
animations.model.exampleAnimation:removeTags("Example", "Player Animations")
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
removeTags(...)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type      | Description | Default |
| ---- | --------- | ----------- | ------- |
| tags | string... | -           | -       |

**Returns:**

| Type                    | Description               |
| ----------------------- | ------------------------- |
| [Animation](#animation) | Returns self for chaining |

</details>

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION AnimationTag -->

## AnimationTag

Object added by AnimationTagsAPI.

This is accessed by indexing animation tags by running `animations:getTags()` after assigning that tag to an animation with `animations.model.exampleAnimation:setTags()`

```lua
animations:getTags().exampleTag:stop()
```

<!-- REGION isPlaying -->

<details><summary><strong>isPlaying()</strong></summary><br/>

Get if any animation with this tag is playing

```lua
local tags = animations:getTags()
print(tags.exampleTag:isPlaying())
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
isPlaying()
```

**Returns:**

| Type    | Description |
| ------- | ----------- |
| boolean | -           |

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION getPlaying -->

<details><summary><strong>getPlaying()</strong></summary><br/>

Returns the animations with this tag that are currently playing

```lua
local tags = animations:getTags()
printTable(tags.exampleTag:getPlaying())
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
getPlaying()
```

**Returns:**

| Type                      | Description |
| ------------------------- | ----------- |
| [Animation[]](#animation) | -           |

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION play -->

<details><summary><strong>play()</strong></summary><br/>

Starts or resumes all animations with this tag

```lua
local tags = animations:getTags()
tags.exampleTag:play()
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
play()
```

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION playing -->

<details><summary><strong>playing()</strong></summary><br/>

Sets the playing state of all animations with this tag. Argument defaults to false

```lua
local tags = animations:getTags()
tags.exampleTag:playing(true)
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
playing(state)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name  | Type    | Description | Default |
| ----- | ------- | ----------- | ------- |
| state | boolean | -           | false   |

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION setPlaying -->

<details><summary><strong>setPlaying()</strong></summary><br/>

Sets the playing state of all animations with this tag. Argument defaults to false

```lua
local tags = animations:getTags()
tags.exampleTag:setPlaying(true)
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
setPlaying(state)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name  | Type    | Description | Default |
| ----- | ------- | ----------- | ------- |
| state | boolean | -           | false   |

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION pause -->

<details><summary><strong>pause()</strong></summary><br/>

Pauses all animations with this tag

```lua
local tags = animations:getTags()
tags.exampleTag:pause()
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
pause()
```

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION stop -->

<details><summary><strong>stop()</strong></summary><br/>

Stops all animations with this tag

```lua
local tags = animations:getTags()
tags.exampleTag:stop()
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
stop()
```

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION restart -->

<details><summary><strong>restart()</strong></summary><br/>

Restarts all animations with this tag from the beginning, even if it was currently paused or playing

```lua
local tags = animations:getTags()
tags.exampleTag:restart()
```

<details><summary><strong>Annotations</strong></summary><br/>

```lua
restart()
```

**Returns:**

| Type                          | Description               |
| ----------------------------- | ------------------------- |
| [AnimationTag](#animationtag) | Returns self for chaining |

</details>

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->

<!-- ENDREGION -->
