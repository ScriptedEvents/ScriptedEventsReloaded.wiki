# What are methods?
Methods are those "commands" that I've been telling you about. These can take certain arguments/parameters and do something with them. These are the building blocks of your scripts.

# What classifies as a method?
For something to be classified as a method by the script, it needs to:
### 1. Be a valid method
```
❌ SendMassiveMessage (Hello, World!)
✅ Print (Hello, World!)
```
### 2. Be the first word in the line
```
❌ test Print (Hello, World!)
✅ Print (Hello, World!)
```
### 3. Start with an uppercase letter
```
❌ print (Hello, World!)
✅ Print (Hello, World!)
```

# What methods can I use?
The `serhelp` command will tell you! If you do `serhelp methods`, you will get a list of all methods you have at your disposal.

> [!WARNING]
By the time you're reading this tutorial, the command could've changed a little. I advise you to verify by yourself if the command matches what is shown here.

Here's a small example of the output: 
```
--- CASSIE methods ---
> IsCassieSpeaking [pure txt] Returns True/False value indicating if CASSIE is speaking.
> Cassie                      Makes a CASSIE announcement.
> ClearCassie                 Clears all CASSIE announcements, active or queued.
> PlayerCassie                Makes a CASSIE announcement to specified players only.

--- Broadcast methods ---
> Countdown                   Creates a countdown using broadcasts.
> Broadcast                   Sends a broadcast to players.
...
```
# How to get information about a specific method?
You can do `serhelp <methodName>` to get info about a specific method. This is the result when running `serhelp Broadcast`