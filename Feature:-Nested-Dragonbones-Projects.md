This feature is for easily nesting and manipulating nested dragonbones projects together.

Basic functionality demonstrated in [this PR.](https://github.com/mauville-technologies/godot_dragonbones/pull/13)

___

## How it works
The basic idea is having the ability to define a parent animation, which can have child animations inserted into specific slots within the parent.

Think putting a gun in a character's hands; or swapping characters clothing. Each of these objects can be animated independently of the parent and added together for form within engine.

![](https://user-images.githubusercontent.com/1694066/89724520-12345300-d9d2-11ea-82c7-8e7919c71a40.gif)
## The goals

1. Able to specify `N` number child animations within the editor
2. These can be displayed within a specified slot in the parent animation. (basic CRUD)
3. Able to independently control the animations for each active child animation.
4. (Optional) Show these in editor?

## The design

1. New `_child_animations` properties on `GDDragonBones` object. `type Object<animation_name, Ref<GDDragonBonesResource>>`
2. New set of functions for basic crud of these animations on the slots
```
# Displays on specified slot
func display_child_animation_on_slot(child_animation_name : string, slot_name : string)

# Removes child animation from any slot
func remove_child_animation(child_animation_name : string)

# Plays animation on child
func play_on_child(child_animation_name : string, animation_name)
...
# all play functions available to parent should be available to child as well.
```

