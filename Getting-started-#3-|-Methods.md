# What are methods?
Methods are those "commands" that I've been telling you about. These can take certain arguments/parameters and do something with them. These are the building blocks of your scripts.

# What classifies as a method?
For something to be classified as a method by the script, it needs to:
1. Be a valid method
```
❌ SendMassiveMessage (Hello, World!)
✅ Print (Hello, World!)
```
2. Be the first word in the line
```
❌ test Print (Hello, World!)
✅ Print (Hello, World!)
```
3. Be the exact same case-wise
```
❌ print (Hello, World!)
❌ PRINT (Hello, World!)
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
You can do `serhelp <methodName>` to get info about a specific method. Let's run the `serhelp Broadcast` command and see what it gives to us:
```
=== Broadcast ===
> Sends a broadcast to players.


This method expects the following arguments:

(1) 'players' argument
 - Expected value: Player variable e.g. @sussyBakas or '*' for all players.

(2) 'duration' argument
 - Expected value: Duration e.g. 5.3s

(3) 'message' argument
 - Expected value: Text value e.g. (Never Gonna Give You Up)
```
Using this information we can quickly make a player broadcast! Let's open the `myScript.txt` file in your `SER` folder, and add the following:
```
Print (Hello, World!)
Broadcast * 3s (Hi everyone! This is a working broadcast!!!)
```
Now if you run this script, you should get a broadcast like this:
![image](https://github.com/user-attachments/assets/ce498f87-68ff-4865-917b-e0bffd0e3f72)
