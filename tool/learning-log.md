# Tool Learning Log

## Tool: **Kaboom**

## Project: **Platform Game**

---

## Learning Log 1 
### 10/23/26:
* Setup Kaboom with their website: [Kaboom - Setup](https://kaboomjs.com/doc/setup) 
* I tinkered with Kaboom by watching this video: [Easy Kaboom Game Developement]( https://m.youtube.com/watch?v=4OaHB0JbJDI&start=106
)
   * After watching 15 minutes of the video I learned the basics of kaboom.js:
   * Draw a map with quotation marks, create a ground with `x` and define it.
   * `body()` adds gravity, `solid() stops sprite from falling`
   * Movement: `onKeyDown('right')` --> makes the sprite move with the right key on the keyboard
     * `player.move(100,0)` --> only makes the sprite move left or right (x-axis)
   * Collision: `destroy()` makes the sprite disappear


## Learning Log 2
### 11/5/26:
* I tinkered with Kaboom by adding a sprite and movement.
  * `setGravity()` adds gravity
  * `body({ isStatic: true })`: makes sure my sprite doesnt fall through the ground
  * `const player = add([ sprite("bean"),])` : adds the bean sprite
  * This is how I made my sprite jump: 
```js
onKeyPress("space", () => {
    player.jump()
})
```
  * This is how I made my sprite move left or right: 
``` js
onKeyDown("left", () => {
    player.move(-SPEED, 0);
})

onKeyDown("right", () => {
    player.move(SPEED, 0);
})
```
## Learning Log 3
### 11/16/26:
* I tinkered with Kaboom by adding coins, allowing the coins to be collected
  * I added `'@'` and defined it as the coin
  * To make the coin collectable i added `player.onCollide` which tell the computer something will happen when the player collides with another object.  
    * By adding `"coin"` the computer knows something will happen when the player collides with a coin.
    * Finally by adding `destroy(coin)` the computer knows when the player collides with a coin the coin will get destroyed. 
  
* I also tinkered with Kaboom by adding a key and door and being able to unlock the door
  * To do this I added `'$'` and defined it as a key and `'-'` and defined it as a door
  * I added ` hasKey = true` to the key so when the player collects a key the computer knows the player has a key
  * This code:
```js
    player.onCollide("door", (door) => {
    if (hasKey === true) {
     const woohoo = add([
        text("Door Unlocked!!"),
        pos(120, 80),
     ])
    }
})
```
* Will allow the message "Door Unlocked!!" to show up when the player has a key and collides with the door

## Learning Log 4
### 11/23/26:
* I tinkered with Kaboom by adding a character and making it interactive:
  * I did this by adding a ghost sprite by defining variable `a` as the ghost
  * Then i added `get("ghosty", { recursive: true})` so the computer looks through all of my code and looks for the `"ghostly"` tag so `.some((g) => player.isColliding(g))` finds the `"ghostly"` tag and calls it `g` so the computer knows if the player is colliding with the ghost is true or false
  * Then I added `if(get("ghostMsg").length === 0)` where `.length` counts how many items with the `"ghostMsg"` tag (0: no items, 2: the text box) and `=== 0` checks if the count is 0 so the text box doesn't spawn multiple times (`.onUpdate` is a loop that runs automatically 60 times per second)
  * Finally i added `else {destroyAll("ghostMsg"); }` so when the player isn't colliding with the ghost the text disappears

## Learning Log 5
### 12/4/26:
* I tinkered with Kaboom by adding spikes and making it interactive 
  * I did this by adding a spike sprite and defining varible `^` as the spike
  * To make the player lose when colliding with the spike i added: 

```js 
scene("lose", () => {
 add ([
    text("You lose.. Loser.."),
    pos(center()),
    anchor("center"),
 ]);
```

* This creates a losing scene so if the player collided with a spike that message will pop up.
* To make this scene actully show up when the player collided with the spike i used `player.onCollide` and `go("lose");` which goes to "lose" which is the name of the scene. 

* I also tinkered with Kaboom by adding a coin counter that counts how many coins the player has. 
  * I did this by creating variable `coinNum` and adding `value` which keeps track of the number of coins collected.
  * Then i used `player.onCollide` so when the player collides with a coin `coinNum.value` will increase the value from 0 to 1 and `coinNum.text` displays the number of coins the player has everytime they collect one.


## Learning Log 6
### 12/7/26:
* I tinkered with Kaboom by adding another level. I wanted the player to get a key that unlocked a door that takes the player to the second level.

  * First I created a variable called `LEVELS` to create an array that stores multiple levels.
  * Then had to wrap all of my code around `scene("game", ({levelId} = {levelId: 0}) => { // code });` so the computer can remove all the blocks from level 1 and then build level 2.
    * `{levelId}` is a parameter for `scene` that stores a number for level 1 or level 2.
    * `{levelId: 0}` will create the first level  
  * Then i added `go("game", {levelId: 0});` which will load the first level
  * To allow the player to get a key and go through the door to go to level 2 I used `player.onCollide` so when the player collides with the door an action will happen.
    * Then inside of `player.onCollide` i added `if (hasKey === true) {` to make sure the play has the key and if its true then this line of code runs `if(levelId + 1 < LEVELS.length)` which checks if another level exists in my `LEVEL` array.
      * Inside the `if statment` i added ` go("game", { levelId: levelId + 1});` so if the `if statment` is true it will go to the next level.



<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
