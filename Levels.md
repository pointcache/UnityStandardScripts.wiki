USTD provides simple starting point for a Level Management system.

USTDLevels use:
 * [[USTDEditorPrefs]]
 * [[ScriptableObjectFactory]]

In USTD [[Level]] is a collection of scenes unified by loading mechanism.

It automatically handles things like path, build settings, in editor opening of all level scenes and so on.
This allows fluid workflow in scenarios like -

you are working on a scene that is just part of the level, i.e. - a city block, then you need to test the whole level,
select the level, launch it, then when you stop playing you will be returned to the scene you were working with.

This also provides a convenient way for multiple people to work on the same location, as level is split into scenes and everyone can work on one scene at the same time.

Please see the video for example:
[VIDEO](https://youtu.be/z63qi5_X0J4)

Classes :
* [[Level]] - container for scenes with additional functionality
* [[Level Activator]] - one time use object that performs the level load
* [[Levels Database]] - holds levels info, is automatically rebuilt on Editor Application state change(convenience/optional)

Editor Classes:
* [[LevelsTools]] - collection of editor related code that streamlines work with levels, adding automation and editor functionality.
