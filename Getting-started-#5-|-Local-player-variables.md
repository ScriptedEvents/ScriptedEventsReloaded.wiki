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