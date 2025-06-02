# How do local player variables differ from global ones?
1. Their value is static; it will not change by itself.
2. They're accessible only in the script in which they were created.
3. You can freely modify their contents.

# How to create a local player variable?
### 1) Use an existing global player variable
```
@myLocalVar = @scpPlayers
```
This will create `@myLocalVar` with the same players that `@scpPlayers` has **in that moment!**
### 2) Get a player value from a method
```
@myLocalVar = JoinPlayers @classDPlayers @scientistPlayers
```
This will get the player value from the `JoinPlayers` method.
### 3) Make an empty variable using `()`
```
@myLocalVar = ()
```

> [!IMPORTANT]
> - Variable name must start with a lowercase letter 
> - Variable name can only be made up of letters and numbers

# Solving problems with global variables
## 1) Global variables changing values mid script
```
  GiveItem @scpPlayers Radio
  Wait 1s
❗ DestroyItem @scpPlayers Radio
```
The issue presented here, where `@scpPlayers` can change its value because of the `Wait 1s` method can be remedied with local variables. 

```
   @playersGivenRadio = @scpPlayers

   GiveItem @playersGivenRadio Radio
   Wait 1s
👍 DestroyItem @playersGivenRadio Radio
```
Now that we use `@playersGivenRadio` variable, we are certain that all radios will be removed from player inventories.
## 2) No global variables that satisfy your needs
If you want to get all players from a room, e.g. `EzGateA`, you will need to check every single player's current room, and add them to your local variable accordingly.
```
@gateAPlayers = ()
for @plr in @allPlayers

 {*room} = Get @plr room
 if ({*room} == UNDEFINED)
  continue
 end

 {roomName} = RoomInfo {*room} name
 if ({roomName} != EzGateA)
  continue
 end
 
 @gateAPlayers = JoinPlayers @gateAPlayers @plr
end
```
In short, we have an empty variable called `@gateAPlayers` and we add players to that variable if their current room is `EzGateA`.

To fully know what is going on here, you will need to learn about loops, conditions, literal variables and object references. 