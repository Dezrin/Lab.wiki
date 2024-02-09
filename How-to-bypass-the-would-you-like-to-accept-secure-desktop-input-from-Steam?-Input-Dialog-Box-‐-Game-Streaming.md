## Workaround for the ``would you like to accept secure desktop input from Steam?`` error when attempting to Game Stream
![image](https://github.com/Dezrin/Lab/assets/8107171/c3228657-d291-4fb0-b6f9-1b2eb1f3b4ee)

Suppose you have 2 PC's, PC A from where you're attempting to stream the game from, and PC B where the game is not installed. 
### 1) On B, RDP into A.

### 2) Launch Steam on both A and B. (On B, you should see "Stream" button on the game you want to play)

### 3) Click ``stream`` button on B. (It will fail because you will see the "_...would you like to accept secure desktop..._" pop-up.)

### 4) Press ``ATL+Tab`` keys and choose the window of your RDP session, so now you can see that on A, your game has been launched.

### 5) On A, launch cmd.exe as an **Administrator**.

### 6) type ``qwinsta`` and press enter.

### 7) You should see the active sessions listed. One of them is your current RDP session, with your username followed. One of them is named ``console`` which is what your Steam on B attempted to login to but failed. Please remember the RDP session ID, with your username followed. (The ID should be an integer.)

### 8) Type ``tscon SESSIONID /password:PWD /dest:console`` in the cmd on A. Change SESSIONID to the number you remembered, and PWD to your normal windows user password, leave the rest intact. Press enter. (This command will attach the RDP session to the console session)

### 9) Once you pressed enter, your RDP to A will immediately disconnect. Now, back to B, on your steam game page, click ``Stop`` button, then click ``connect`` button, you are ready to remote play.