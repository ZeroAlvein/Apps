# ZoomKit
Is a tool to help you zoom in stuff but also draw or type on screen  

You only need ZoomKit.exe  
On 1st run it will create settings.ini next to it which will hold all settings ZoomKit have  

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6cd4286e-ec0f-4b2e-861e-b26b5ac38bdd" />

<img width="1872" height="759" alt="image" src="https://github.com/user-attachments/assets/1a1bafc0-6050-4c2c-b7d4-494749f06b8c" />

This is heaveily based on [ZoomIt](https://learn.microsoft.com/en-us/windows/powertoys/zoomit)  
I did not need recording or countdown so i did not ask claude to add them but you can  
Just drop BUILD.bat and main.cpp from COMPILE zip into claude chat and ask whatever you want  

# App  
When you launch ZoomKit nothing will show up run it again and settings window will pop up  
Or after 1st launch (if you did not disable it) it will show up in settings  
But ZoomKit is meant to work in background  

# Modes  
You have 4 main modes Zoom, Draw, Text and Lens modes  
Each mode have its own hotkeys which vary depending on what you are doing  
For example if you go to Draw mode Ctrl + Shift + 2 you can hold LMB to draw a rectangle  

Generally you go into zoom mode and now pressing LMB will go into draw mode  
T into text mode where you have hotkeys for going directly for any tools or hold hotkey to trigger tool only when holding its hotkey  
RMB or Esc by default exit modes alt + f4 or windows key would be your panic keys to get out of everything  

By default you start in zoom mode and then can go into text and/or draw mode and you gonna exit them in order you entered them  
Where last mode you exit will always be zoom mode  

# Hotkeys  
I have mouse with side buttons so i just set X2 + LMB for going into Zoom mode and X2 + RMB for going into Draw mode  
Then X2 + MMB for going into Lens mode  
Pressing Tab will toggle between filled rectangle and hollow rectangle  
Holding Shift will make rectangle have even walls  
Holding Ctrl will center rectangle from where you started to draw  
Holding Alt will evenly expand rectangle walls  
Holding Ctrl + Alt will allow you to rotate rectangle  

Q and W generally changes tools or their properties  
Tab changes secondary properties for example when drawing a arrow Q W changes end of arrow but Tab changes where arrow head is  
Same can be done to line and rectangle  
However Tab in lens mode or zoom mode will freeze or un freeze screen  
In lens mode hotkeys work only if lens is docked to cursor or when cursor is on lens  

A and S changes opacity  
Z and C or Alt + 1 / 2 changes colors where  
X will change color to blur  
Ctrl + 1 / 2 or mouse wheel up /down will change size of your tool  
And so go on but better look up hotkeys in hotkeys tab since you can change them  

# Lens mode  
You can hold left shift while lens is docked or undocked + cursor is on lens to show up cross  
That cross will move with your mouse and if you drag it out of lens then lens will stay in its place but will zoom where cross was dropped  
RMB on lens or in docked lens to exit it  

You can grab lens by its edge to resize it  

Q W will cycle trough lenses Rectangle > Capsule > Circle  
You can adjust lens (rectangle) corners with Z X keys  
C will toggle click trough lens  

# Compile  
If you wanna compile it yourself then just download ZoomKit COMPILE.zip  
Run BUILD.bat and on 1st run it will download zig into tools folder which can take few minutes  
Any following build will take like 5-10 secs  
After successful build .exe will land in dist folder  

Made with Claude AI  

# Enjoy <('.'< )
