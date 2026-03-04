# Roblox-UI-progress-bar-for-obbies

**ADD THIS SCRIPT TO A LOCAL SCRIPT UNDER A SCREENGUI NAMED PROGRESSGUI IN THE STARTERGUI FOLDER**

**ALSO ADD A FRAME NAMED ProgressBarBackground AND ADD YET ANOTHER FRAME INSIDE THE ProgressBarBackground NAMED ProgressBarFill THEN CUSTOMIZE HOWEVER YOU WANT**

----------Customization preferences---------------
I have the ProgressBarBackground at the top of my screen and it goes horizontally but you could make it vertical as well and anywhere. Just make sure to put ProgressBarFill Size as {0, 0},{0, 0} so it starts at the beginning of the bar

----------Checkpoint and code recognition---------
This code recognizes asset names and uses that to work. You need to have the respective names for each of the assets or you can change the code to recognize different names, for example there is a code that searches for a folder named "Checkpoints":

local CHECKPOINTS_FOLDER = workspace:WaitForChild("Checkpoints")

**IMPORTANT** To properly use the code you have to:
1. either organize all the checkpoint spawns into a folder named "Checkpoints" with each of the spawn points being 1 2 and 3 or Checkpoint 1 Checkpoint 2 and Checkpoint 3 etc.
2. Change the Checkpoints in "Checkpoints" to the folder you keep your checkpoint spawns in (and yes please be organized and use a folder)

----------Optional Avatar Icon Display------------
There is a few pieces of code in here that can make the players roblox icon move as the progress bar fills. Just add an ImageLabel to ProgressBarBackground and name it AvatarIcon then place it where the ProgressBarFill starts
