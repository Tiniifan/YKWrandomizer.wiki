### Disclaimer
This tutorial is only for the CITRA Android user, if you use a version of Yo-Kai Watch 2, take the Psychic Specter.
- When a text is between quotation marks it's to focus the text, never put quotation marks in the name of your folder/files
- when I use the word .fa, I mean the file yw1_a.fa (for YKW1) or yw2_a.fa (for YKW2) or yw_a.fa (for YWK3)
- A windows computer (or one that can run .exe) is recommended, without it you can't randomize yokai watch
- Citra MMJ is recommended


### Download Stuff
1. Download [kuriimu-v1.0.15-47d7462b.rar](https://github.com/IcySon55/Kuriimu/releases/download/v1.0.15/kuriimu-v1.0.15-47d7462b.rar)
2. Download [YKWrandomizer](https://github.com/Tiniifan/YKWrandomizer/releases/download/1.1.0.0/YKWrandomizer.exe)
3. Download and install Winrar (if you don't have it): https://www.win-rar.com/start.html?&L=0
4. Now you can extract kuriimu-v1.0.15-47d7462b.rar with winrar, you get 3 applications kuriimu, karameru and kukki and lots of files, we will use this application later

### Dump your game
1. We will use the citra emulator to dump the game data, download citra here: https://citra-emu.org/
2. If you have your rom on your phone connect your phone to your computer and put the rom on your computer
3. Run Citra
- If your rom is a .3ds: On Citra click on "Add new game path" and select your "Rom 3ds" folder. Now citra can load all your roms in the home! 
- If your rom is a .cia: On citra click on "File" > "Install a .cia" and install your .cia
4. On Citra do a right Click on your Yo-Kai Watch game and click on "Extract romfs"
5. Wait... 
6. When it's done Citra open a new window with the content of your Yo-Kai Watch game
7. Copy the file yw1_a.fa (for YKW1) or yw2_a.fa (for YKW2) or yw_a.fa (for YWK3)
8. Create a new folder in a safe path (a location you can easily access)
9. Rename the new folder to "Yo-Kai Watch Random"
10. Click on "Yo-Kai Watch Random"
11. Create a new folder in "Yo-Kai Watch Random"
12. Rename the new folder to "ExtractedRomFs"
13. Paste your .fa file in ExtractedRomFs folder

### Extract the .fa content
1. Run Karameru.exe (from kuriimu-v1.0.15-47d7462b folder)
2. On Karameru Open your .fa file (from Yo-Kai Watch Random/ExtractedRomFs folder)
3. On Karameru, in the left side you will be able to see the name of the .fa, do a right click on the name and select "Extract" option
4. Wait the extract process
5. When it's done, you can close Karameru. I recommend to make a copy of the extractedromfs folder, it will save your time if you want to do a new random

### Randomize your game
1. Run YKWrandomizer, if you have a warning from your antivirus, allow the file is a fake positive (the file is 100% clean, if you don't trust me, stop the tutorial)
2. On YKWrandomizer click on Open and select your extractedromfs ((from Yo-Kai Watch Random/ExtractedRomFs)
3. Choose your options, all options are explained [here](https://github.com/Tiniifan/YKWrandomizer/wiki/Features)
4. When you have selected all your options click on "Randomize (Save)" button
5. Wait... (if you have an error during the random process, join the discord)
5. The random process take almost, if you exceed 5 minutes close the application and retry the tutorial
6. When it's done the application says "Randomized successful!", you can close the application

### Save face_icon.xi
(ONLY if you have randomized the tribes, legendary and the rarity of yokais otherwise skip this step)
1. Run Kukki.exe (from kuriimu-v1.0.15-47d7462b folder)
2. Go to Yo-Kai Watch Random/ExtractedRomFs and click on yw1_a_fa.fa (for YKW1) or yw2_a_fa.fa (for YKW2) or yw_a_fa.fa (for YWK3) folder
2. Go to /data/menu/face_icon and open face_icon.xi
3. On Kukki click on "Image" > "Import PNG" and select face_icon.png (make sure you are in the face_icon folder to see the png)
4. Confirm and click on "File" > "Save"
6. When it's done close Kukki

### Replace file in .fa
1. Run Karameru
2. On Karameru open your .fa file (from Yo-Kai Watch Random/ExtractedRomFs)
3. On Karameru, in the left side you will be able to see the name of the .fa, do a right click on the name and select "Replace" option
4. kararemeru will open a new window, click on ok to confirm.
5. Karameru says "replaced x files" (x is just a random number)
5. Wait
7. When it's click on "File" > "Save"
8. Close Karameru

### Patch your game
1. Copy your .fa file (from Yo-Kai Watch Random/ExtractedRomFs) (Make sure your copy the file and not the folder!!!)
2. Connect your smartphone with your computer
3. Open smartphone folder
5. Click on citra-emu folder (depending on your CITRA version the name of this folder may change)
6. Click on load folder (if you don't have the folder create it)
7. If you don't see mods folder create a "mods" folder
8. Click on mods folder
9. Create X folder
Replace X by the correspondent Title ID

|Name|Region|Title ID|
|:----------|-------------|------|
| Yo-Kai Watch |Europe|0004000000167800|
| Yo-Kai Watch |Oceania|000400000017C200|
| Yo-Kai Watch |US|0004000000167700|
| Yo-Kai Watch 2 Psychic Specter|Europe|00040000001B2900|
| Yo-Kai Watch 2 Psychic Specter|Oceania|00040000001B2800|
| Yo-Kai Watch 2 Psychic Specter|US|00040000001B2700|
| Yo-Kai Watch 3|Europe|00040000001D6800|
| Yo-Kai Watch 3|US|00040000001D6700|

10. Click on the X folder
11. Create "romfs" folder
12. Click on romfs
13. Paste your .fa file here
14. Disconnect your smartphone and run citra run the game and the game should be randomized


### Game isn't random
If your game isn't random after this tutorial, before asking for help on the server check this:
1. On your X folder you you must have a folder named romfs
2. In the romfs folder you must have a FILE (and not a folder) called: yw1_a.fa (for YKW1) or yw2_a.fa (for YKW2) or yw_a.fa (for YWK3)
3. Check that game patching is enabled with luma
4. Try to start again from step 5 and check when you replace the files that karameru tells you it has replaced the files, if it tells you 0 files replaced there is a big problem!
5. If it still doesn't work ask for help [here](https://discord.gg/3wKp5ZxA9N)