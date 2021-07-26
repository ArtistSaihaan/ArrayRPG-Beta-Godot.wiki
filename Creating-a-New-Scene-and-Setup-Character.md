Now you will learn how to create new empty scene which is able to work with this plugin  
  
Open the folder **addons>array_rpg** in godot's file system  
You will see four more folders. One of them is named 'Scenes'. Open that  
You will find 'EmptyScene.tscn'. Duplicate that scene and name your scene  
We'll refer scene's root node (Spatial). Its Default Name is 'EmptyScene' so we'll refer it like this  
Create a script on EmptyScene but before we edit the script, you have to do some settings  
You will see a bunch of nodes parented inside of a 'PlayerCharacter3D' node. That's a custom node added by the plugin  
Click on that node and you can see we could change some properties which are speed and health. Set it as you want  
For my case I set the speed to 10 and health to 100  
  
![](https://picc.io/BjJP0tO.png)  
  
Now can you see two timers in PlayerCharacter3D.  
First is **DetectionRateTimer**, don't ask me what it does just set its time to 0.01 and enable autostart  
  
![](https://picc.io/0nb8PDi.png)  
  
The second timer **VulnerableTimer** decides how much time it will take the enemy to hit once. I will not change anything of this timer  
  
Now let's code something. But before we code we have to see something.  
In two custom nodes, PlayerCharacter3D and ItemDetector3D has a custom array property called 'Define'  
  
![](https://picc.io/2AazVSQ.png)  
  
![](https://picc.io/aoyloIw.png)  
  
Click on Array(size [size]) in the side of define property.  
It will reveal the names of property which has to be set by code.  
  
![](https://picc.io/daTRApQ.png)  
  
![](https://picc.io/DSW10uz.png)
