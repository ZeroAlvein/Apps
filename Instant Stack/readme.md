# Instant Stack  
A tool to help you get quick access to apps/shortcuts/folders/files you use the most  
  
<img width="916" height="583" alt="IS" src="https://github.com/user-attachments/assets/37dcac1f-8565-4763-a8ba-6cff3bd3ea93" />
  
Think like folders on your phone where you group apps into a folder and it opens bubble (stack) with multiple icons    
<img width="624" height="224" alt="image" src="https://github.com/user-attachments/assets/6f0422ed-19a1-40c6-94e2-066abfe95445" />
  
But Instant Stack have tabs which allow you to view in such bubble different folders of your choosing  
Which hold different apps/shortcuts/folders/files  
<img width="903" height="373" alt="image" src="https://github.com/user-attachments/assets/12703e60-eb0b-4abd-a135-9809f73adbbc" />
  

## 1 - Overview  
I was using [Standalone Stack 2](https://www.youtube.com/watch?v=TSQeXKU3KaY) for years to keep my desktop empty and speed up my workflow  
But its kinda slow and was missing tabs to view different folders  
So i used claude to build me version i wanted which is ultra lightweight and fast and have tabs  
  
Magic behind it is that you have one icon you click which temporally opens chat stack of icons  
Think of it like folders on android  
<img width="900" height="554" alt="image" src="https://github.com/user-attachments/assets/3b02802c-5526-4594-9eb6-67a99b4aac81" />

With Tabs you see on top you can quickly access multiple folders at once  
Each with their own files  
<img width="903" height="373" alt="image" src="https://github.com/user-attachments/assets/fb970d90-c358-45d7-9967-e21812eb7b0d" />
  

You may ask but why not just use folders with shortcuts to other folders in it?  
Let me put it this way  
Use folders for 1 day and use Instant Stack for 1 day and decide yourself which is better to use  

Anyway thx to Standalone Stack 2 i kept my desktop totally empty using my desktop only as purgatory for files  
But i would advise not to use Instant Stack as file browser but more like quick access to apps/folders  

  
## 2 - Tabs section in stack  
  
Once you open stack on top you will see tabs section  
<img width="902" height="32" alt="image" src="https://github.com/user-attachments/assets/5ccdb420-9226-4aec-96a1-9242d826458b" />

Going from left to right 1st you see Up arrow which takes you one folder up from your current folder
Right from it are your Tabs which you can click to view different folders  
Right from it if all tabs can't fit tabs section you will see <- -> Left and Right arrows to shift tabs you see  
Next is Refresh icon which will refresh all icons you see right now (useful if you change shortcut icon)  
Right from it we have Show more icon which is grayed out if all your icons fit current tab  
But if not it will allow you to show rest of icons from your folder in current tab  
Next Open in explorer which opens current folder in which you are in explorer window  
And in far right we have Settings button which i bet you did not guess it opens settings window  

Next to Instant Stack.exe you will have iconcache.bin which holds data of icons in your tabs to load them faster  
Delete it to force refresh all icons in all tabs if refresh button don't work  
<img width="359" height="145" alt="image" src="https://github.com/user-attachments/assets/7a91d283-e1ab-49fd-b1de-6270892484cd" />

  
  
## 3 - Settings  

All settings are stored in settings.ini file next to Instant Stack.exe  
So consider this being portable app  
Only exception is autorun setting which is stored in registry  
In STACK tab in settings you have button to view that registry key  
And trick is you can have multiple folders with Instant Stack so each key = different folder  
Allowing you to set up multiple stacks if you need to (also you can have multiple stack icons in tray)  
Tray is also called notification area which is that part of taskbar with clock next to it  

<img width="253" height="111" alt="image" src="https://github.com/user-attachments/assets/a45df434-2192-4f12-ad98-8b83ef68a02b" />

  
## 4 - Managing tabs  
  

I will go over what can be cryptic and leave out what should be obvious but remember you can copy your settings.ini as backup  
And now you can mess around with your stack as you wish to find out what is what  
Heck even duplicate Instant Stack folder and run duplicate and mess it up while keeping original copy  
Since it allows multiple instances and all are independent  

<img width="803" height="584" alt="image" src="https://github.com/user-attachments/assets/9e5ace6f-aa1e-48b3-8cef-cef8d92e8f22" />
  
Under TABS tab you see 2 arrows they are visible only if your tabs don't fit that preview box below it  
And are used to shift view left and right to show other tabs  

That preview section where you see your tabs is not only a preview but here you actually click on tab you wannaa manage  
Click on tab to adjust its values like name size colors and stuff  
You have Add Remove button which do what they say but also <- Left Right -> buttons which allows you to move tabs left and right  

On right under preview box Preload tab button when its red its enabled when its not red its disabled  
Preloading helps load tab icons faster BUT its already absurdly fast (i would dare to say INSTNAT) and it have little difference  
But if you use external drives or network drives then this actually will help load them faster  
General tip -> in 99% cases you don't need it  

Between Right > and Preload tab buttons you see 2 sliders one for Tabs other for text  
They are opacity sliders so if you have only one tab you can decrease tab and text opacity to 0 to not see any tab at all  
Yet be aware invisible tabs are still clickable  
  
If you select different tab it show its index number under Add button (this is my 6th tab)  
<img width="773" height="193" alt="image" src="https://github.com/user-attachments/assets/b10e97fe-e744-4d4c-b2a1-1c9aa857abea" />

Some settings are general for all tabs but some are per tab with ability to surpass them  
For example Tabs style is general for all tabs  
And keep it mind its for tabs in tabs row where most settings here affect how stuff look in this exact tab  
But Tab color is per tab  
That is why you see some names of settings have "Tabs" indicating its for all tabs and some have "Tab" indicating its for selected tab  
And we can totally make each tab have its own background and text color  
Yet selected font itself is shared per all tabs (you can select fonts from your windows font list or hit + button to add your own from file)  
<img width="810" height="596" alt="image" src="https://github.com/user-attachments/assets/59780a47-c462-4daa-b862-9736c7dca85d" />
  
Layout determines shape of stack bubble which by default is set to manual  
Which takes amount of columns and rows from setting below it  
<img width="383" height="82" alt="image" src="https://github.com/user-attachments/assets/d640befe-0133-4678-8e95-28345cb2cf07" />
  
However you have option to set it to adjust automatically to horizontal rectangle or square  
<img width="386" height="107" alt="image" src="https://github.com/user-attachments/assets/e8aea85e-95c1-42ee-8149-d521a0394cbf" />
  
Tab width will work per tab and affect tabs on top of stack  
Fit to name - will fit tab to tab names no matter their length ignoring fixed width (number left from it)  
Fixed width - will make tab width you set in fixed width left from it  
Limit to fixed width - will set width of tab to name but will not exceed fixed width (in that case it will be like LongName...)   
<img width="485" height="123" alt="image" src="https://github.com/user-attachments/assets/a6116368-9bee-4a40-aa4f-8676023e1db1" />

Where these toggle switches are to supres other tabs settings and use tab 1 settings   
Which will allows to have different colors on all tabs for example  
<img width="781" height="527" alt="image" src="https://github.com/user-attachments/assets/68fdf3bb-81b5-4a25-8a7d-6b8d2da81835" />
    
  
## 5 - ICONS tab  
  
This tab is meant to control how icons are displayed in stakc  
<img width="771" height="525" alt="image" src="https://github.com/user-attachments/assets/91136aea-4a5e-4f23-907f-622b1fe1dd3c" />
  
Hide extensions will work only for file extensions but not for shortcut extensions so it will not affect Paint.lnk  
Hide shortcuts .lnk will hide extensions from shortcuts  
Hide shortcut marks will hide this arrows you see in bottom left of each shortcut  
<img width="183" height="180" alt="image" src="https://github.com/user-attachments/assets/739f0957-0252-4670-a899-0a3572335163" />

Hide shortcut icons will hide all shortcuts  

These settings in Icons tab i wanna to be global  
But you could ask AI to make each tab have their own Icons settings  


## 6 - STACK tab  

Open folders in stack  
<img width="770" height="524" alt="image" src="https://github.com/user-attachments/assets/18bebbb0-e3d2-4210-a8e0-58beb1358592" />

You can set it never and folders will open in explorer (exploer window will open up) or set it to always or key comobo and they will open in stack   
I set mine to open with LMB + RMB combo otherwise if i just left click them they will open in new explorer window 

And here pro tip  
As you see you can make Instant Stack appear in tray area and it will be new icon per folder  
For example you can have "Instant Stack" folder and another "Instant StackGames" folder  
Both of them will have their own settings and their own tray icon and unique registry key for starting with windows  
  
BTW pointer is that little arrow  
<img width="156" height="151" alt="image" src="https://github.com/user-attachments/assets/d388086e-bf66-4d48-8495-998f69508f04" />


## 7 - Tips and tricks  

You now should be aware you can have Instant Stack in tray area but on all my screenshot you see i have it left from tray area  
To get it there you right click taskbar and choose "tools bars" (should be on top) and just add new one  
  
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
Then either use Quit Instant Stack button in settings or ctrl + alt + delete and kill Instant Stack.exe process  
If you have Instant Stack in tray then simple right click it > exit  

This seems obvious but in case it isn't  
<img width="786" height="223" alt="image" src="https://github.com/user-attachments/assets/ea4d1e59-1d57-44bc-b548-406af58117a4" />

See how i have tabs 2 to 4 with different alignment for their 1 2 3 texts?  
I simply added spaces before and/or after text in Tab name box

If you right click task bar and choose settings then scroll down little more than half way trough window that opens  
You will see under Taskbar Notification area "Select which icons appear on the taskbar"  
This will allow you to toggle Instant Stack to be always visible  

Also notice how i added 0 or Z to some shortcuts to force them to be at beginning or end of the list of icons  
This way stuff i use the most is always either at beginning or start of the list  
I did ask claude and it is possible to manually arrange icons like add such feature  
But i am fine with adding numbers to icons or Z  
If you would want such feature just ask AI to implement it
  

## 8 - Compiling and .exe  

You just need Instant Stack.exe then put it in some folder and just run it  
Go to STACK tab to show it in tray area or read section #7 for putting it left from tray area like i did  

You can also download Instant Stack COMPILE.zip which have almost everything you need to compile it yourself  
Only thing missing is zig in tools folder but that is on purpose cause zig takes 350 mb +/-  
Just run BUILD.bat and on 1st run zig will be downloaded to tools folder (it takes around 5 mins)  
Then it will compile Instant Stack.exe into dist folder  
Any following build will take like 10-20 secs  
If everything went good then after build console window will just close itself  
Otherwise if any errors window will stay open displaying exact errors  

And if you wanna more features or change something just drop BUILD.bat and main.cpp (its in src folder) into AI chat box  
Then just ask whatever you want for example you could add to it [Rocket Dock](https://www.youtube.com/watch?v=-R-pKDX-a7c) functionality  
But also ask for ability to arrange icons in tabs as you please instead of forcing alpha-numeric order

And keep in mind generally AI should only require main.cpp but it won't hurt to show it BUILD.bat 
 
You can put your own icons in src folder as well as give to some AI BUILD.bat and main.cpp which is in src folder  
And then ask something like "i wanna have option to set fixed stack position" or "add select language and add different languages"  
Whatever you can think of so have fun with it   


# ENJOY <('.'< )
