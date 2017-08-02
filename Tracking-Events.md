The extension sends the following events to [mixpanel](https://mixpanel.com/):

1. Database load
2. Menu open
3. Replay import
4. Replay preview
5. Replay record
6. Replay render

Validation errors when doing one of the above will also include some info from the replay itself, like a truncated part of the replay that didn't pass validation.

Here is an example entry for recorded replay:

![recorded replay info](http://i.imgur.com/3cXWCT7.png)

