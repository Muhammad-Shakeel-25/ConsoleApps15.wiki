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
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/Muhammad-Shakeel-25/ConsoleApps15/blob/master/ConsoleAppProject/Images/cd.PNG)
## Testing: Screen Shots
![Screen Shot](https://github.com/Muhammad-Shakeel-25/ConsoleApps15/blob/master/ConsoleAppProject/Images/1.PNG)
![Screen Shot](https://github.com/Muhammad-Shakeel-25/ConsoleApps15/blob/master/ConsoleAppProject/Images/2.PNG)
![Screen Shot](https://github.com/Muhammad-Shakeel-25/ConsoleApps15/blob/master/ConsoleAppProject/Images/3.PNG)
![Screen Shot](https://github.com/Muhammad-Shakeel-25/ConsoleApps15/blob/master/ConsoleAppProject/Images/4.PNG)
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280  |OK |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560  |OK  |
| 03 | Feet to Miles | feet = 5280 | 1.0 |1.0   |OK  |
| 04 | Feet to Miles | feet = 10560 | 2.0 |2.0   |OK  |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 |1609.34   |OK  |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 3218.69  |OK |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 |1.0   |OK  |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2.0  |OK  |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 |3.28084   |OK  |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168  |OK  |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 |1.0   |OK  |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 |2.0   |OK  |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message |  | |
| 02 | Invalid unit | choice = 55 | Error Message |  | |
| 03 | Invalid number | choice = "miles" | Error Message |  | |
## Evaluation (10 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. There is only 4 unit of length to pick from
2. No Graphic user interface
3. Can add short names of units like centimetre (cm) for Feet (ft)
4. Can measure things other than length
5. Application is offline so people can't access from internet.