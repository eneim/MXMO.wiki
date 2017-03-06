Welcome to the MXMO wiki!

---

MXMO is developed as the result from JINS MEME Hackathon @ Tokyo 2017/02

![In Game Screenshot](https://github.com/eneim/MXMO/blob/master/art/device-2017-03-06-231731.png)

Basic concepts and usage:

- It is a 1 to 1 TicTacToe game, both non-Meme user and Meme user (require a Meme to play) can play.

![Start Screen](https://github.com/eneim/MXMO/blob/master/art/device-2017-03-06-231322.png)

- Start screen allows the following actions:
  - Clear cached Gyro sensor data (used to calibrate the Meme).
  - Clear old Username set.
  - Start new game.

- For Normal User (i.e non-Meme user), actions are straight forward, no Bluetooth is required.

- For Meme User, the following guide need to be taken care:
  - At first start, user will be asked to Calibrate the Meme. It tracks Gyro data and find the stable position. In about 15 seconds, **User must not move his head much** to prevent noise. The calibrate logic is deadly simple, so it is not always accurate.
  - Always start the app with no Bluetooth ON, the App will automatically turn it on.
  - Even if it is an Meme User (ALS patient, for example), some steps need the help from others: Open the App, Close the App, Press buttons from the Start screen.
  - Normally, **Meme User should join the game secondly**.

- In-game guide for Meme User:
  - There are 2 MODEs: Game Mode and Chat Mode: an ***YAW_LEFT*** action will switch to Game Mode, an ***YAW_RIGHT*** action will switch to Chat Mode. There is no indicator for current Mode (due to the lack of developing time).
  - In Game Mode: there is a Cursor showing for both Players. It is only helpful for Meme User.
    - An ***EYE_TURN_RIGHT*** will move the Cursor forward to the next empty cell.
    - An ***ROLL_RIGHT*** has the same effect.
    - An ***YAW_LEFT*** will check the Cursor and update the game. Because this action can be missed with the Game Mode/Chat Mode switch, so it is recommended that Meme User join the game later.
    - An ***PITCH_BACKWARD*** can also check the Cursor.
  - In Chat Mode: only Emoji is available in chat. There are pre-defined Emoji stored on Firebase server.
    - An ***EYE_TURN_RIGHT*** will open the Emoji dialog if need, and select the next Emoji.
    - An ***ROLL_RIGHT*** has the same effect.
    - An ***YAW_RIGHT*** will submit the Emoji to chat. There is no need to care much about this, because Chat is just for fun.
    - An ***PITCH_FORWARD*** can also submit the Emoji. This action is easily triggered, so the chat panel can be filled by Emoji by this action.