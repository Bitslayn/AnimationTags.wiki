# Assigning Tags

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

# Accessing tags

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

Head over to the documentation page to view a list of all methods