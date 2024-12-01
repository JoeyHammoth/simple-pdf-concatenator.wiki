## Background 🌌 ##
As mentioned before, this project is mainly used as a means for me to handle a large number of pdf files that I need to sort out. The project itself is quite improvised with no extensive planning involved. It's mostly a Java refresher and an introduction to Swing, so I didn't do any sort of prep like sketching what the UI looks like, etc. 

## Optimizations 🔨 ##
After I was done with the bulk of the project, I figured it was a good idea to optimize the application a bit. Initially, the application was laid out such that everytime a new menu was accessed, a new instance of that menu was created. This worked fine, but I thought there was going to be some problems when it comes to memory since a lot of these new instances were going to be redundant. So I decided to utilize the singleton design pattern on the 4 menus (main, concat, reverse, merge). But this ended up making the whole thing much slower after accessing different menus for a couple of times. I don't really know why this is, but one theory is that it might have to do with recursive method calling, where a menu calls a method of another menu which calls a method of itself and this repeats over and over again, causing an exponential increase in time complexity. I decided that this was probably not going to work so I came up with four ideas. 

### Idea #1: Store Instances of the 3 Other Menus in each Menu ###
As the title suggests, each menu class will store seperate instances of the other 3 menus as seperate static attributes. This could decrease the time complexity since it's not calling the static getInstance() method of each menu class everytime it wants to access that menu, but instead it just access the menu through the stored attributed.

### Idea #2: Pass Around the same Instances of the 4 Menus between each other ###
Have the Main class implement an interface that stores references to all 4 menu instances and pass these around through compile-time polymorphism. This would increase coupling between classes but what can ya do...

### Idea #3: Create a new Instance for each Menu every set Number of Accesses ###
Since creating a new instance resets everything, we can create a new instance for each accessed menu after a set number of times that menu has been accessed. This can be achieved using inheritence. 

### Idea #4: Forgo the Optimization Idea Completely ###
Since it works well without any optimizations, why change it? Also, the JVM garbage collector will probably handle this, making it a non-issue.

### Update #1 (3:42 AM 27/11/24) ###
I tried a number of options. First, I tried having all instances of all menus referenced in the interactable interface. I thought that an interface housing an attribute of a reference instance of a class that implements that same interface is not possible, but it turns out it is. Alas, this turned to naught since the same performance issues still remained. Thus, I tried to do idea #3 where I created an abstract class that contained a bunch of counters. Long story short, this didn't work as well. In the end, I'm just gonna stick with #4 and forget that I even tried to do this stuff. If anyone can help me understand this mess that would be greatly appreciated!!! Anyways, I'm gonna go to sleep since my head is about to explode 🤯

### Update #2 (11:26 PM 28/11/24) ###
Alright, so a bit of an update. I decided to go for idea #4 and let the garbage collector deal with everything. Please lmk if there are any other way to optimize cause frankly, I'm out of ideas. But, as a consolation prize, I decided it would be a good idea to make the JFrame itself a universal and have it be in the Interactable interface as a public, static and final attribute used by all 4 menus. Initially, this frame was passed on between the 4 different menus by having it be a argument in each of their constructors, but this was obviously bad design due to high coupling, so I think this is a welcome change overall. 

## Extension #1: Applying Functions on Multiple PDFs at Once 🥇 ##
For the first extension, I decided to have the program be able to deal with multiple pdf documents at once. This means that for concatenation, you are able to concatenate more than 2 pdf files at once and for reversing, you are able to concatenate more than 1 pdf file at once. I decided that for the GUI, I wanted to keep it simple and have a plus button sit just between the input and output fields. If the user clicks on it, the button will be replaced by an input field and everything below will move downwards in order to facilitate a new plus button directly below the newly created field. Pretty simple design and I hope that it will be pretty straightforward.

### Update #1 (11:26 PM 28/11/24) ###
I'm pretty much 80% complete when it comes to creating the multi reversal feature. One confusion that popped up was that I thought there needed to be some counter that counts the number of times the add bbutton has been pressed since I thought that the naming for each chooser instance has to be unique to be added inside the list. But I remembered that you can just add the same integers to a list so this must not be the case. Since we are calling a method from each of these instances, having them be named the same could cause some issues, but since we are referring to them by their index in the list itself, it shouldn't be an issue. If a counter was necessary I initially thought that I had to create an abstract class that contains a mutable counter, but while typing this out, I realized that I could've gotten the size of the input list itself and and added that to the name of each instance. Whatever the case may be, I'm gonna try to keep this as simple as possible. All that's left to do now is to change some stuff in the multireverse class, have the multireverse menu use the multireverse class instead of the reverse class and replace the old reverse menu class with this new one 😃

### Update #2 (9:18 PM 29/11/24) ###
The multiple file reversal feature has been fully completed! Have also increased the frame window height to accommodate a maximum of 8 different files that can be reversed at the same time. Now, onto implementing multiple (>2) pdf concatenation! 

### Update #3 (11:41 PM 29/11/24) ###
Multiple concatenation feature has been fully implemented. Thus, this extension feature has been fully implemented!

## Extension #2: Saving Filled-In Fields 🥈 ##
For the second extension, the idea is to have the system save any filled-in fields so that when the user goes back to a specific menu, all the previously filled-in fields would still be there and not be blank. This can also be an optimization extension, where we have an abstract class  that contains all of the fields and it's saved there, decreasing the amount of repeated functions and attributes across all of the menus. My intuition is to first create that abstract class and put in all the common stuff across all the menus into it. Additionally, after everything has been instantiated once, instead of the singleton idea, it may be better to use the setVisible() method that would hide or show each component. This would hopefully maintain decent performance since there is no single access point to a singular instance that would cause congestion, but instead it's just a matter of turning stuff on and off. Now that I think about it, it may be better to just keep all of the fields unique to each menu instead of having an overarching abstract class since using the latter would cause the same filled-in fields to appear across the 3 functionality menus. Alright, screw it. I'm just gonna create a separate interface filled with common multiple menu methods and utilize that showing and hiding idea and see what happens 🤷

### Update #1 (11:35 AM 1/12/24) ###
Extension has been fully implemented! I have implemented the entire setVisibility system and everything now works pretty well. Initially, there were problems pertaining to the GUI not showing up fully when entering a menu for the first time and you would need to press some buttons in order for everything to show up fully. I suspect that it might be due the createMenu() method, so I decided to omit that entirely and put all of it inside the constructors. That fixed the issue but resulted in the directory fields not showing up. After some experimentation, this was caused by the setting the frame to visible in the Chooser class. So I deleted that and made sure that the add button is hidden when all of the space is used up and now everything works!!!

## Extension #3: Highlighting Unfilled Required Fields  🥉 ###
This extension is pretty self explanatory. If the user has not filled in any required fields and clicked on the concatenate/merge/reverse button, the system will highlight these fields in order to prompt the user to fill them in. Maybe also add an asterisk next to the required fields initially as a means of conveying that information in a clearer way.

### Update #1 (1:36 AM 2/12/24) ###
This took way longer than expected where I had to add a number of few methods in the menu and chooser classes. Overall, pretty tough. 