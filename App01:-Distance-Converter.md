# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.     
6. A Mobile Phone App version of the converter
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
![App01 Class Diagram](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/Class%20Diagrams/App01%20Class%20Diagram.png)

## Console Testing: Screen Shots (16 Marks)
![Screen Shot](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing%20Images/Testing%20Image%201.png)
![Screen Shot](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing%20Images/Testing%20Image%202.png)
![Screen Shot](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing%20Images/Testing%20Image%203.png)
![Screen Shot](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing%20Images/Testing%20Image%204.png)
![Screen Shot](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing%20Images/Testing%20Image%205.png)
![Screen Shot](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing%20Images/Testing%20Image%206.png)
![Screen Shot](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing%20Images/Testing%207.png)
![Screen Shot](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing%20Images/Testing%208.png)
## Unit Testing (24 Marks)
![Unit Testing](https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/App01/Testing%20Images/Testing%20App01.png)

## Web App Screen Shots (16 Marks)
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Web/App01%20Web%20Test%201.png" width="400" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Web/App01%20Web%20Test%202.png" width="400" />  
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Web/App01%20Web%20Test%203.png" width="400" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Web/App01%20Web%20Test%204.png" width="400" />
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Web/App01%20Web%20Test%205.png" width="400" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Web/App01%20Web%20Test%206.png" width="400" />  
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Web/App01%20Web%20Test%207.png" width="400" />    
<img src="https://github.com/JamieChopra/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Web/App01%20Web%20Test%208.png" width="400" /> 
  
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | Successful |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | Successful |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1 | Successful |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2 | Successful |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609 | Successful |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 3218 | Successful |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1 | Successful |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2 | Successful |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | Successful |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | Successful |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1 | Successful |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2 | Successful |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message |  | Attempted to implement but had issue |
| 02 | Invalid unit | choice = 55 | Error Message | Prints "You have entered an invalid value." | Successful |
| 03 | Invalid number | choice = "miles" | Error Message | Prints "You have entered an invalid value." | Successful |

## Evaluation (20 Marks)
1. An improvement that can be made to further this application is the addition of Yards and Kilometres, this would allow for a larger range of calculations and account for all measurement
units.
2. Allow the user to save conversions for future reference, this addition to the web app would encourage users to return to the website.
3. Adding error message for invalid distance, I was unable to implement this error message as every time a string was input the application would crash.
4. Improving the web presentation, the html of the web view could be improved with the addition of buttons and a better layout, however this was limited by my knowledge of CSS and HTML.
5. The final improvement and necessary improvement would be to make the web app public, however this would require a web server in order to host it and a greater knowledge of HTML and CSS.