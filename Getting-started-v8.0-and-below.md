## Getting Started

The instructions below are only required for versions before v0.9.0. If you installed the latest version you can ignore everything else here. You should be able to open the program out-of-the-box.

### Windows Users

If you are using Windows, the native command prompt will not properly display colors. If you don't care about the colors, a non-colored version of the program is provided. Just run the executable of the uncolored version and you should be good to go.

If you want the colors to display properly, you will have to use another terminal. I personally use the VSCode terminal, but I'm sure there are others that work with colors too.

So, if you really want the colors to work on Windows (ignore this if you're getting the uncolored version) first get and install [VSCode](https://code.visualstudio.com/download)

Once VSCode is running, on the top-left, click File>Open Folder, then open the folder you downloaded the tool at.

Once your folder is opened, click Terminal>New Terminal and then a terminal should open. 

![117](https://i.imgur.com/MBGC7HF.png)

Now to open the executable in the terminal, type this into the terminal

> ./Folder-Organizer-Tool-colored-v0.8.0.exe

and then the program should run!

![118](https://i.imgur.com/nFGDl2F.png)

### Linux Users

After downloading the file, extract it to some directory. Open your terminal and use the following commands

> cd /to/your/path

> ./Folder-Organizer-Tool-colored-v0.8.0-linux

![104](https://i.imgur.com/Vji4paQ.png)


### Mac Users, or those using Python in general

If you are running the program with Python, make sure that you first download python. Then download the colorama package via pip

> pip install colorama

Then change to the directory you installed the files and run the program with these commands (replace \path\to\file\ with the directory you used)

> cd \path\to\file\

Then just run main.py via the python command.

> python main.py