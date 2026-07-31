This is not a guide I've made myself, but one I took from a friend and formatted to look nice in this wiki. If you want to add an announcer that doesn't exist in FFXIV, you will have to bring your own audio files and follow the below guide. I wish you good luck. Please do share any and all custom announcers you make with this. I would love to see them!

## Step Zero

When using VFXEditor (VFXEditor), make a habit of saving your progress as you go. There is an auto save function that you can turn on in the settings that can be turned on as well. Make peace with the fact you will at some point crash your game, it is part of the experience in putting together your own mods in any capacity.

## Step One

Download the VFXE, NPCA (NPCAnnouncer) & Penumbra plugins if you have not.

In NPCA, click on **[Character, Event and Voiceline Management]**. Afterwards, select **[Create Shoutcasts]**.

Next, open **[Step 2: Audio Selection]** and select **[Orphaned Voice Lines]**.

The disconnected nature of this option will make it the most easy to manipulate for our purposes.

## Step Two

Select one of the voice lines in the **[Orphaned Voice Lines]** window. The options available to you at this point, for the most part, are viable candidates for replacement.

The most important detail to keep in mind is that the voiceline you select will only work if activated in Penumbra's **[Default]** collection. What this means is that your finished sound modification will always play when called by the game - not just when NPCA calls it. I would recommend choosing voice lines from content you do not go into often if you do not want to have the custom sound file playing in it. You can also simply turn off the sound file before going into said content, or again make peace with the jank in the moment.

I will select the first option in **[Orphaned Voice Lines]**, `#8201000`. After making our selection, the window will confirm directly beneath. In our case, it should read `[Chosen Sound Path: sound/voice/vo_line/8201000_en]`. Either keep your current NPCA window open, or take the time to write down this information down. You will need it in the following step to properly create your sound modification.

## Step Three

Next, we will make use of VFXE. When you open VFXE, it will default to the VFXEditor window. In the VFX window, locate **[File]** and follow the options to the right until you find **[scd]**. Select this option to open the Scd Editor window. This is the window that we will make use of to create the sound modification that NPCA will use.

Lower in this window you will see the fields **[Loaded Scd]** and **[Scd Being Replaced]**. This is where we will be placing the prior selected sound path. In my case, this will be `[sound/voice/vo_line/8201000_en]`. Please note that when copying the sound path over that it is absolutely mandatory to add the file type **[.scd]** to the pathing, resulting in the complete path in my case reading `[sound/voice/vo_line/8201000_en.scd]`. Failure to append the file type will result in the sound modification not being completed.

Once the fields in the Scd Editor window have been correctly input, press enter on each field to lock it in.

## Step Four

Now you will find further options available in the Scd Editor window. For our purposes, we only need to navigate lower in the window to find **[Audio 0]**. Using the sound player to the right, you can press play in order to confirm that the sound file playing matches your selection in NPCA. Once you are sure of this, you will be ready to replace the sound file with one of your choosing.

There are many options one could replace the sound file with, though I am sure you have specific ones in mind that brought you here. The only detail you need to keep in mind when importing to the Scd Editor is that the sound file type MUST be **[.ogg]** or **[.wav]**. Before you import the sound file, it is a good idea to double check the file on your operating system. If the file type is not **[.ogg]** or **[.wav]**, I would strongly suggest using a program like Audacity to convert the file type. While the Scd Editor does a wonderful job on its own, file types outside the suggested ones will sometimes outright crash your FFXIV client. When working on modifications, I find this makes me very angry. Your mileage may vary.

When you are ready, navigate to the right side of the Scd Editor window and select **[Replace sound file]**. This is represented by the furthest right circular icon with an arrow pointing upwards. When you hover your mouse over the icon, you will also see **[Replace sound file]**. Selecting this option will open a new window: **[Import File]**. Navigate to where your desired sound file is and select it as the replacement.

After you have made this selection, attempt to play the sound file again in the Scd Editor window. If done correctly, you will hear the file you selected.

## Step Five

Next, you will select the big green button **[UPDATE]**.

> **!! IMPORTANT:** VFXEditor makes a live change to the game when you do this. In my experience, after using the **[UPDATE]** option for any reason it is a good idea to restart the game after you make all your changes in VDXEditor. If you choose to not heed this advice, there is a very strong chance that your game will eventually crash. Mine makes as habit of doing this when switching areas, or more infuriatingly when using Return in Frontlines. I cannot stress enough that you should take the five minutes to restart. You will be a happier person in the long run.

Now, go back to NPCA and select **[Orphaned Voice Lines]**. Highlight the choice you made originally, and press play to test that the sound was properly replaced. If this is correct, then you are almost done. Navigate back to the Scd Editor and this time select **[Export]** from the top most row of options, then select **[Penumbra]**. The window will then open to allow you to name the modification, along with the long list of different file types to be exported from your work. Select the circle next to **[Scd]** to confirm what you wish to export, then navigate to the top right **[Export]** button.

Once you have saved the file, open Penumbra and import this file as you would any other mod. Make sure that when you activate this modification it is under the **[Default]** collection, otherwise NPCA will not be able to read it.

From here, you can then use NPCA to create the voiceline of your desires using the audio file you had in mind.

## Step Six
(addendum by spide-r)

Once you have added the voicelines, you may wish to modify an existing icon. The plugin uses "Battle Talk Face" which is a sheet you can browse ingame with different tools. I recommend this website: https://exd.camora.dev/assets/ui/icon/073000/073000.tex This should link you directly to all of the battle talk icons this plugin can use.

Pick one that isn't used, and do not forget to update the high resolution icon as well!

I am not 100% on how to modify this with VFXEditor, but if you've gone this far I believe in your skills.



## Conclusion

These steps can be repeated in order to do this for each sound file, and if doing this multiple times sounds tedious to you then you can attempt to modify several sound files at once by creating new tabs in the Scd Editor.

This will conclude the steps to take in modifying sound files for use in NPCA.

*See you all out in the killing fields.*