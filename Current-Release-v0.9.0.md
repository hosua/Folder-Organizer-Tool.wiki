# Table of contents

- [How to use the Folder Organizer GUI](#how-to-use-the-folder-organizer-gui)
  - [Extract files containing](#extract-files-containing)
  - [Keep files containing](#keep-files-containing)
  - [Alphabetize Folders](#alphabetize-folders)
  - [Extract all folders in the directory](#extract-all-folders-in-the-directory)
  - [Extract duplicates](#extract-duplicates)
  - [Extract extras](#extract-extras)

# How to use the Folder Organizer GUI
When you first open the program, enter the directory you wish to organize on the left side of the window. You can either copy & paste it directly into the text box or click browse and navigate to it. 

![0](https://i.imgur.com/JsyqLRI.png)

After that, on the right-hand side of the window, you will see a drop-down box that lets you select a function. Here is a quick rundown of what they all do.

![1](https://i.imgur.com/CPr3n3E.png)

Note: Some functions require you to enter an argument (text box right below the drop-down box), while some do not. Make sure you understand what each one does so you can use them properly.

You can also view a quick help by selecting the function and then clicking the help button. 

## Extract files containing
This function requires an argument. In my example, I will enter (Japan) as an argument to extract all the Japan ROMs into a folder.
You will always be asked for confirmation before continuing.

![2](https://i.imgur.com/vF7hBIJ.png)

Now all Japan ROMs will be separated into their own folder

![3](https://i.imgur.com/ooy3Q8f.png) ![4](https://i.imgur.com/iRoqGJ3.png)

## Keep files containing
This function also requires an argument. In this example, I will enter (USA to keep. Note that I leave out the closing parenthesis to include multi-region releases that are named (USA, Europe) for example. Depending on your ROM set, some ROMs will have the tag (World). Don't forget those too!

![4](https://i.imgur.com/uUfyCaM.png)

Now I will have kept any ROMs that had "(USA" in their name, and any other ROMs will be moved into a folder named 'Extracted'.

![5](https://i.imgur.com/iPECCoI.png) ![6](https://i.imgur.com/oTil780.png)

## Alphabetize Folders

This function takes a number as an argument and sorts your files into alphabetically named folders where the argument determines how many letters each folder will have. So if I enter 4 as an argument, my folders will be named 'ABCD', 'EFGH', etc.

In this demonstration, I will use 5.

![6](https://i.imgur.com/CaVBuKV.png)

Now all the files will be sorted into alphabetical folders.

![7](https://i.imgur.com/LMi0LkW.png) ![8](https://i.imgur.com/RMZy063.png)

## Extract all folders in the directory 

If you've been following this guide, you will probably end up wanting to undo some changes. Use this function to do that. Note that this will extract all folders in the directory, not just the ones that were created by the program.

For this function, you won't need to enter an argument. If you used one before, you can just leave it in there, it won't have any effect on anything.

![8](https://i.imgur.com/r5ApR21.png)

Now all your files should be unorganized again.

![9](https://i.imgur.com/AbUsa1R.png)

Note that if you had any subdirectories in those folders, you will have to run the function again to extract all of them.

## Extract duplicates

This function finds any duplicate titles and moves them into a 'Duplicates' Folder for you to manage yourself. You will not need to enter an argument. It gets the ROM titles by detecting all characters up to the first '(' in the file name, so your ROMs will need to be properly named. Please note that this function will also detect multiple-disc games as duplicates, I'm still trying to figure a way around this.

![10](https://i.imgur.com/aHbhWvP.png) 

Now all duplicate titles will be in their own folder.

![11](https://i.imgur.com/aoEzNuE.png)


## Extract extras

This function will get all ROMs tagged as betas, demos, aftermarkets, unlicensed, prototypes, BIOS files, etc., and move them into their own folder. Since most people consider these ROMs as clutter, I figured bundling these tags into one function would be useful. You will not need to enter an argument for this function either. 

![12](https://i.imgur.com/O7NiCnZ.png)

Now all the files will be organized into their own folders in the 'Extras' folder.

![13](https://i.imgur.com/GCn2rbj.png)

In the extras folder, you will find all the ROMs organized into their respective categories. If a ROM fits into multiple, it will be placed into the first category that it fits into. It will not be duplicated.










