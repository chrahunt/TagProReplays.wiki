The extension exposes an API that allows userscripts to capture replays. The presence of the extension can be verified by checking for `TagProReplays` on a game page.

```javascript
if (typeof TagProReplays !== "undefined") {
  // ... initialization here...
}
```

The `TagProReplays` object exposes a single method:

**`capture(opts)`**, where `opts` is an object with the following keys:
* `player_id` (int) - if the current user is a spectator, then the player id is set to the value of this parameter, which must correspond to an id of a player in the game.
* `name` (string) - if provided, then the value of this property will be used for the name of the replay. If not provided, a default is used.
