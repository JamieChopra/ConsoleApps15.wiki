# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period (will have to be minutes in the console app)
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
![Case Diagram](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/UML%20Case/Post%20Message.png)
![Case Diagram](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/UML%20Case/Post%20Photo.png)
### UML: Class Diagram (14 marks)
![Class Diagram](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/Class%20Diagrams/App04%20Class%20Diagram.png)
## Testing (18 marks)
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%201.png" width="250" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%202.png" width="250" /> 
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%203.png" width="250" />
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%204.png" width="250" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%205.png" width="250" /> 
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%206.png" width="250" />
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%207.png" width="250" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%208.png" width="250" /> 
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%209.png" width="250" />
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Testing/App04%20Testing%2010.png" width="250" />

## Evaluation (20 Marks)
1. When creating a photo post, the user is required to manually create a timestamp, this could be changed by automatically implementing it into the code, therefore when creating a photo post the timestamp will be automatically generated.
2. Allow users to upload their own pictures to the web application, this would increase usability as the users would no longer be required to choose from the limited variety of pictures that are available to be uploaded.
3. Some of the views and layout when using mobile technology is limited and certain aspects are cut off the screen view, therefore the implementation of scalability when changing the size of the web application can be improved, however this would require a greater understanding of HTML and CSS.
4. Comments are only viewable once a message / photo post is directly accessed by a user, therefore this could be improved by presenting the comments along with each individual post.
5. The presentation of the posts feed could be improved, this could be implemented by a switch in the HTML layout of the posts page and create a more readable and interactable page in which you could directly like, unlike and comment on a post.