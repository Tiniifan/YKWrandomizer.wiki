### Disclaimer
This tutorial is only for the 3DS user, if you use a version of Yo-Kai Watch 2, take the Psychic Specter.
- You must have a 3ds with custom firmware, without it you can't play yo-kai watch random
- A windows computer (or one that can run .exe) is recommended, without it you can't randomize yokai watch
- When a text is between quotation marks it's to focus the text, never put quotation marks in the name of your folder/files
- when I use the word .fa, I mean the file yw1_a.fa (for YKW1) or yw2_a.fa (for YKW2) or yw_a.fa (for YWK3)

### Download Stuff
1. Download [kuriimu-v1.0.15-47d7462b.rar](https://github.com/IcySon55/Kuriimu/releases/download/v1.0.15/kuriimu-v1.0.15-47d7462b.rar)
2. Download [YKWrandomizer](https://github.com/Tiniifan/YKWrandomizer/releases/download/1.2.0.0/YKWrandomizer.exe)
3. Download and install Winrar (if you don't have it): https://www.win-rar.com/start.html?&L=0
4. Now you can extract kuriimu-v1.0.15-47d7462b.rar with winrar, you get 3 applications kuriimu, karameru and kukki and lots of files, we will use this application later

### Dump your game
1. There are several methods to dump your 3ds game, in this tutorial I will use the method with GodMod9 so make sure you have GodMod9, if you don't have GodMod9 search on google/youtube how to get it. You can also dump your game with citra, see step 2 3 of the citra method
2. Open this link https://gist.github.com/PixelSergey/73d0a4bc1437dbaa53a1d1ce849fdda1
3. Follow "Extracting RomFS from a 3DS game cartrige" If you have the cartrige of your Yo-Kai Watch game or "Extracting RomFS from an installed title"
If you have your Yo-Kai Watch game installed on your 3ds
4. When you finish dumping your 3ds game, connect your 3ds to your computer
5. Go to your 3ds files /gm9/out and Copy the file yw1_a.fa (for YKW1) or yw2_a.fa (for YKW2) or yw_a.fa (for YWK3)
6. Create a new folder in a safe path (a location you can easily access)
7. Rename the new folder to "Yo-Kai Watch Random"
8. Click on "Yo-Kai Watch Random"
9. Create a new folder in "Yo-Kai Watch Random"
10. Rename the new folder to "ExtractedRomFs"
11. Paste your .fa file in ExtractedRomFs folder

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

### Replace files in .fa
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
2. Connect your 3DS with your computer
3. Open 3DS folder
4. Click on luma folder
5. If you don't see titles folder create a "titles" folder
6. Click on titles folder
7. Create X folder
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

8. Click on the X folder
9. Create "romfs" folder
10. Click on romfs
11. Paste your .fa file here
12. Disconnect your 3DS
13. Boot your console while holding (Select) to launch the Luma configuration menu
14. Use the (A) button and the D-Pad to turn on the following: "Enable game patching" (In some cases it may already be enabled. If so, proceed to the next step)
15. Press (Start) to save and reboot
16. Your game is randomized! Now you can run the game


If your game isn't random after this tutorial, before asking for help on the server check this:
1. On your X folder you you must have a folder named romfs
2. In the romfs folder you must have a FILE (and not a folder) called: yw1_a.fa (for YKW1) or yw2_a.fa (for YKW2) or yw_a.fa (for YWK3)
3. Check that game patching is enabled with luma
4. Try to start again from step 5 and check when you replace the files that karameru tells you it has replaced the files, if it tells you 0 files replaced there is a big problem!
5. If it still doesn't work ask for help [here](https://discord.gg/3wKp5ZxA9N)