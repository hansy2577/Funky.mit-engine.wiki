# custom notes speed
the most minial notes speed is `0.35` ( really really slow ), i strongly not recommended to exceed this speed 
> risk to break notes scroll

# FMS-engine 
`FMS-engine` is a important part of funkin.mit engine, it work same like a game engine for the game.<br><br><br>

## FMS-playAnim
`FMS_playAnim()` can be used for play custom characters (dad, gf, bf) anim
```js
FMS_playAnim(characterName="string",animName="string",isLooping="boolean");
```
exemple : 
```js
// play *player* *cheer* animation without looping it
FMS_playAnim("bf","cheer",false);
``` 
avansed exemple : 
```js
// play in loop *opponent* *sad* animation every time the player do a good notes hit
function onNotesHit(longNotes) {
  FMS_playAnim("dad","sad",true);
}
```
```lua
-- in jlua
function onNotesHit(longNotes)
  FMS_playAnim("dad","sad",true);
end
```