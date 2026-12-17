# Instant Stack
A tool to help you organize shortcuts/folders you use the most


## 1 - Overview  
I was using [Standalone Stack 2](https://www.youtube.com/watch?v=TSQeXKU3KaY) for years to keep my desktop empty and speed up my workflow  
But its kinda slow and was missing tabs to view different folders  
So i used claude to build me version i wanted which is ultra lightweight and fast and have tabs  
  
Magic behind it is that you have one icon you click which temporally opens chat stack of icons  
Think of it like folders on android  
<img width="945" height="571" alt="image" src="https://github.com/user-attachments/assets/d9231766-ed79-4f42-a820-7a9ab6884c3b" />  

With Tabs you see on top you can have access to multiple folders at once  
Each with their own files  
<img width="919" height="392" alt="image" src="https://github.com/user-attachments/assets/712c71ef-cdb4-4db4-b967-fc60f6406da8" />  
  
Thx to it Standalone Stack 2 i kept my desktop totally empty using it only as purgatory for files  
But i would advise not to use it as file browser but more like quick access to apps/folders  

  
## 2 - Tabs section in stack  
  
Once you open stack on top you will see tabs section  
<img width="919" height="51" alt="image" src="https://github.com/user-attachments/assets/76cebb62-ddce-4964-8164-7444fc523a66" />

Going from left to right 1st you see Up arrow which takes you one folder up from your current folder
Right from it are your Tabs which you can click to view different folders  
Right from it if not all of your tabs fit tabs section you will see <- -> Left and Right arrows to shift tabs you see  
Next is Refresh icon which will refresh all icons you see right now (useful if you change icon for shortcut)  
And next to Instant Stack.exe you will have iconcache.bin which holds data of icons in your folders to load them faster  
Delete it to force refresh all icons in all tabs if refresh button don't work  
Right from it we have Show more icon which is grayed out if all your icons fit current tab  
But if not it will allow you to show rest of icons from your folder in current tab  
Next Open in explorer which opens current folder in which you are in file explorer window  
Hand for adding/removing icons from your tabs or renaming them  
And in far right we have Settings button which i bet you did not guess it opens settings window  
  
  
## 3 - Settings  

All settings are stored in settings.ini file next to Instant Stack.exe  
So consider this being portable app  
Only exception is autorun setting which is stored in registry  
In STACK tab in settings you have button to view that registry key  
And trick is you can have multiple folders with Instant Stack so each key = different folder  
Allowing you to set up multiple stacks if you need to (also you can have multiple stack icons in tray)  
Tray is also called notification area which is that part of taskbar with clock next to it  

<img width="157" height="153" alt="image" src="https://github.com/user-attachments/assets/a39ac25b-19f2-4d18-9b12-25dc8f387f20" />

  
## 4 - Managing tabs  
  

I will go over what can be cryptic and leave out what should be obvious but remember you can copy your settings.ini as backup  
And now you can mess around with your stack as you wish to find out what is what  
Heck even duplicate Instant Stack folder and run duplicate and mess it up while keeping original copy  
Since it allows multiple instances and all are independent  

<img width="809" height="592" alt="image" src="https://github.com/user-attachments/assets/6232d7de-b5cc-46c1-acbe-51d5c3d881fb" />
  
Under TABS tab you see 2 arrows they are visible only if your tabs don't fit that preview window below it  
And are used to shift view left and right to show other tabs  

That preview section where you see your tabs is not only a preview but here you actually manage your tabs  
Click on tab to adjust its values like name size colors and stuff  
You have Add Remove button which do what they say but also <- Left Right -> buttons which allows you to move tabs left and right  
  
If you select different tab it reflects its index number under Add button (this is my 5th tab)  
<img width="776" height="150" alt="image" src="https://github.com/user-attachments/assets/85a3ff39-673a-4bd8-86b8-84b4d4aff638" />

Some settings are general for all tabs but some are per tab with ability to surpass it  
For example Tabs style is general for all tabs  
But Tab color is per tab  
That is why you see some names of settings have "Tabs" indicating its for all tabs and some have "Tab" indicating its for selected tab  
And we can totally make each tab have its own background and text color 
<img width="766" height="364" alt="image" src="https://github.com/user-attachments/assets/81da34ed-e671-43e5-8f7d-f9210ed1886f" /> 

Tab width will work per tab  
Fit to name - will fit tab to tab names no matter their length ignoring fixed width (numbers right from it)  
Fixed width - will make tab width you set in fixed width rgiht from it  
Limit to fixed width - will set width of tab to name but will not exceed fixed width (in that case it will be like LongName...)   
<img width="375" height="138" alt="image" src="https://github.com/user-attachments/assets/1de6513b-0eb2-4f31-8e70-e5599ba7fc53" />
  
Where these settings are to supress other tabs settings and use tab 1 settings    
<img width="386" height="75" alt="image" src="https://github.com/user-attachments/assets/2ece1244-f02c-4175-abb5-db643bf2d0db" />
  
Preload tab - is meant to load this tab as soon as possible and keep it in memory  
Cost is low but if you gonna have tons of tabs with tons of icons it can become demanding  
So best option is to preload tabs you mostly use while they will still open fast anyway  
Remember last tab - is used when you open your stack and switch to other tab  
Then click on some icon or outside of stack so it closes THEN when you open stack again it will open on last tab you was in  
<img width="210" height="76" alt="image" src="https://github.com/user-attachments/assets/3bc381d7-0153-4742-b796-635cb5c12377" />
  
  
## 5 - ICONS tab  
  
This tab is meant to control how icons are displayed in stakc  
<img width="775" height="558" alt="image" src="https://github.com/user-attachments/assets/9c636ccd-94d9-4a71-9399-11365cbc6d72" />
  
Here only confusing parts are
Hide extensions will work only for file extensions but not for shortcut extensions so it will not affect Paint.lnk  
Hide shortcuts .lnk  
Hide shortcut marks will hide this arrows you see in bottom left of each shortcut  
<img width="183" height="180" alt="image" src="https://github.com/user-attachments/assets/739f0957-0252-4670-a899-0a3572335163" />

Hide shortcut icons will hide all shortcuts in that folder  


## 6 - STACK tab  

Open folders in stack  
<img width="780" height="527" alt="image" src="https://github.com/user-attachments/assets/990b7843-5d91-4d2b-8d6c-9954a86f18f3" />


You can set it never and folders will open in explorer (exploer window will op up) or set it to always or key comobo and they will open in stack   
I set mine to open with LMB + RMB combo otherwise if i just left click them they will open in new explorer window 

And here pro tip  
As you see you can make Instant Stack appear in tray area and it will be new icon per folder  
For example you can have "Instant Stack" folder and another "Instant StackGames" folder  
Both of them will have their own settings and their own tray icon and unique registry key for starting with windows  
  
BTW pointer is that little arrow  
<img width="156" height="151" alt="image" src="https://github.com/user-attachments/assets/d388086e-bf66-4d48-8495-998f69508f04" />


## 7 - Tips and tricks  

Remember in TABS tab you have 4 toggle switches to use same settings on all tabs  
You now should be aware you can have Instant Stack in tray area but on all my screenshot you see i have it left from tray area  
You right click taskbar and choose "tools bars" (should be on top) and just add new one  
  
Now i go to some folder i am not gonna touch (for example Instant Stack folder is good for it) create in it new folder  
And while i am in editing its name i hold LEFT ALT and on numpad (keys right from arrows) i press 0 1 6 0 then release LEFT ALT  
This creates empty space in name but its not exactly a "space" like one made by pressing space but its some unique character  
Which you can paste multiple times into name and so you can have multiple files in one folder with NO VISIBLE NAME  
  
<img width="921" height="133" alt="image" src="https://github.com/user-attachments/assets/ef4912e9-9988-4392-968b-1fc8d296dd2a" />

And as you see i have 2 icons i put into that folder
One is Instant Stack with one of such invisible space where other is Gdevelop with two of such invisible spaces  
In that new tools bar i just navigate to that folder and bam its there left from tray area  

<img width="921" height="274" alt="image" src="https://github.com/user-attachments/assets/2100d6bf-dc6c-48f7-bf30-552624b55101" />

Then you can unlock taskbar to move left and right your new tools bar  
  
<img width="1077" height="343" alt="image" src="https://github.com/user-attachments/assets/b9c052ca-3707-415e-8833-f06763342d29" />


No matter do you launch it like me from task bar or do you use tray area  
If you wanna improve speed at which it 1st start (which is absurdly fast compared to Standalone Stack 2)  
Then keep Start with Windows switch ON  

There will be Instant Stack.exe process running in processes so if you wanna move folder with Instant Stack or delete it  
Then either use Quit Instant Stack button in settings or ctrl + alt + delete and kill Instant Stack.exe  

This seems obvious but in case it isn't  
<img width="765" height="134" alt="image" src="https://github.com/user-attachments/assets/24acc843-1e71-466b-9e60-7d7a9d7a4413" />

See how i have tab 1 text aligned to right then 3 to left and 2 in center? Well i just added extra spaces in name  
HAXOR  

If you right click task bar and choose settings then scroll down little more than half way trough window that opens  
You will see under Taskbar Notification area "Select which icons appear on the taskbar"  
This will allow you to toggle Instant Stack to be always visible  

Also notice how i added 0 or Z to some shortcuts to force them to be at beginning or end of the list of icons  
This way stuff i use the most is always either at beginning or start of the list  
I did ask claude and it is possible to manually arrange icons like add such feature  
But i am fine with adding numbers to icons or Z  
If you would want such feature just ask claude
  

## 8 - Compiling and .exe  

For it to work you just need Instant Stack.exe then put it in some folder and just run it  
Go to STACK tab to show it in tray area or read section #7 for putting it left from tray area like i did  

You can also compile it yourself almost all files are in Instant Stack COMPILE.zip  
Only thing that is missing there is zig which will be downloaded automatically (to tools folder) once you run BUILD.bat  
It can take few mins to download but after that any build you will make will take something between 10-20 secs  

You can put your own icons in src folder as well as give to some AI BUILD.bat and main.cpp which is in src folder  
And then ask something like "i wanna have option to set fixed stack position" or "add select language and add different languages"  
Whatever you can think of so have fun with it  

After compiling is done Instant Stack.exe lands in dist folder and you can move it to its own folder  
Also console window will just close automatically and only stay open if there will be any errors  


# ENJOY <('.'< )
