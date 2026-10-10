# custom notes speed
the most minial notes speed is `0.35` ( really really slow ), i strongly not recommended to exceed this speed 
> risk to break notes scroll

# characters/.FMC
a **.FMC** is the characters data where the animation/delay/scale even scripts are in ( just like **characters.json** if you know **Pysch engine** )

composition :
```json
  "alt name":"boyfriend",  // character alt name
  "icon": "bf",  // icon folder
  "position": [0,0],   // character position ( in w.i.p )
  "scale": 1.3,    // scale
  "flipX ?": false,    // flip the position
  "Padding Length ?":true,  // use a xml frame naming animation or a default one-
  //exemple: "anim0.png >> anim19.png" xml : "anim0000.png >> anim0019.png"
```
# easing 
**linear :**

* linear  
* linear(0, 0.25, 1)
* linear(0, 0.25 75%, 1)

**ease :**
* ease                  
* ease-in               
* ease-out              
* ease-in-out           

* cubic-bezier(0.25, 0.1, 0.25, 1)

**step :**
* step-start            
* step-end             

* steps(4, end)
* steps(10, jump-both)

more value [here !](https://andrewraycode.github.io/easing-utils/gh-pages/)

```js
// you can use this for that    ex: "ease"
// rotate the game
var myEase = "ease-in";
var myAnimation = FMS_makeCSSanim("GAME",1,myEase,"1",[
  { transform: 'rotate(95deg)' }
])
myAnimation.play();
myAnimation.onfinish = function(){}
```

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