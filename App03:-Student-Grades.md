# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

[You can add a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)
![Google Pie Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Pie%20Chart.jpg)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
![UML Case](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/UML%20Case/App03%20UML%20Case.png)
### UML: Class Diagram (16 Marks)
![Class Diagram](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/Class%20Diagrams/App03%20Class%20Diagram.png)
## Testing
### Example Screen Shots (36 Marks)
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/App03%20App%20Testing%201.png" width="250" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/App03%20App%20Testing%202.png" width="250" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/App03%20App%20Testing%203.png" width="250" /> 
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/App03%20App%20Testing%204.png" width="250" />  

<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/App03%20Web%20Testing.png" width="250" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/App03%20Web%20Testing%202.png" width="250" /> 
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/App03%20Web%20Testing%203.png" width="250" />
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/App03%20Web%20Testing%204.png" width="250" /> 
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/App03%20Web%20Testing%205.png" width="250" />

### Results of Unit Testing (44 Marks)
![Unit Testing](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Testing/Test%20Explorer.png)
## Evaluation (20 Marks)
1. On the console application allow a user to add students to the list (or create a list of students themselves), this would increase the usability of the application however it is already implemented into the Web Application version.
2. Allow the user to add their own chart for the grade boundaries for their given class, this would help users of the web application in showing their students how close they were and how far they were giving them the motivation to work harder for a better grade.
3. Add a view only screen for the users, this would increase the usability of the application as a teacher could use the application to store students marks and allow them to separately access their own mark without being able to edit it.
4. The addition of a comment that can be added to each student mark, if the view only screen for the users was implemented, this could further the application and allow a teacher user to present their students with improvements that can be made to their work in order to gain a higher mark/grade.
5. The addition of multiple marks for a student, most modules in courses require multiple tests/coursework pieces and therefore each require marks, these could then be combined to create a final mark for the module for a user.