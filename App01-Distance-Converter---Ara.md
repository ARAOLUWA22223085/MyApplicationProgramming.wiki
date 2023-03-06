# App01: Distance Converter

## Description

This App allows the user to convert distances measured in one unit of distance
into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements

### Basic Features (45%)

The application should:-

> 1.    Output a heading with the name of the application and the name of the programmer.
> 2.    Input any valid distance measured in miles
> 3.    Convert that distance into feet
> 4.    Output the equivalent distance in feet
> 5.    Input a distance in feet and convert it to miles
> 6.    Input a distance in miles and convert it to metres

The input and output should accept numbers that include the decimal point.

This app can use the fact that 1.0 miles is exactly 5280 feet.

This app can use the fact that 1.0 miles contains 1609.34 metres

### Advanced Features (75%)

To develop these advanced features the whole application needs to be refactored
and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

> 1.    Prompt the user to select which unit to convert from (Miles, Feet or Metres)
> 2.    Prompt the user to select which unit to convert to (Miles, feet or Metres)
> 3.    Convert the from distance entered into the to distance using the selected units.
> 4.    Output the distance in the to distance units.
> 5.    Output an error message when an invalid distance is entered
> 6.    Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)

Only one of the the following features is required to achieve an outstanding application

> 1.    A Mobile Phone App version of the distance converter or
> 2.    A console version that offers a choice of at least 6 different units of length ([See Unit Converters](https://www.unitconverters.net/))

# UML Design

### activity diagram

_The student should replace this diagram with their own activity or use case diagram using a different colour other than blue._

### Class Diagram

_The student should add a Class diagram of their completed App01 here_

# Required Screen Shots

### Screen Shot 1
One Sample Conversion with valid data The student must replace this screen shot with a similar one containing their name.

![Screenshot 2023-03-06 193934](https://user-images.githubusercontent.com/114756077/223244661-0ceff4e8-7583-432c-8cf3-dc59b6cfc187.png)
![Screenshot 2023-03-06 195904](https://user-images.githubusercontent.com/114756077/223244739-605a3409-c5c8-4a61-a06c-6db293d9ad6a.png)

### Screen Shot 2
Entering an invalid distance. This should show a user entering an invalid
number (a negative number or a number containing letters or symbols) and the system
display a sensible error message and prompts the user again.

![Screenshot 2023-03-06 211811](https://user-images.githubusercontent.com/114756077/223244783-2dc225df-0eea-4a31-9b5a-a7b6cce2ccb7.png)

### Screen Shot 3
Entering an invalid choice of distance unit. If choices of distance units are 1 to 3
then entering 4 should lead to an error message and a repeated request for a choice.

![Screenshot 2023-03-06 215838](https://user-images.githubusercontent.com/114756077/223244839-5b5a026f-f014-455f-8535-743669dff51b.png)

### Screen Shot 4
Screen shots showing that the outstanding features are working

# Feature Testing

### Unit testing (50% of testing)

For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

### Valid BlackBox

| Test No | Proposed Test | Data Entered  | Expected Result | Actual Result | Comment | 
| :---:   | :---: | :---: | :---: | :---: | :---: |
| 01      | Miles to Feet   | miles = 2.0 | 10560 | 10560 |
| 02      | Feet to Miles   | feet = 10560 | 2.0 | 2.0|
| 03      | Miles to Metres | metres = 2.0 | 3218.69 | 3218.69|
| 04      | Metres to Miles | metres = 3218.69 | 2.0 | 2.0|
| 05      | Metres to Feet  | metres = 2.0 | 6.56168 | 6.56168|


### Invalid BlackBox

| Test No | Proposed Test | Data Entered  | Expected Result | Actual Result | Comment | 
| :---:   | :---: | :---: | :---: | :---: | :---: |
| 01      | Invalid distance   | miles = -1.0 | Error Message & repeat | Error Message & repeat |
| 02      | Invalid Unit Choice | metres = 900 | Error Message & repeat | Error Message & repeat |

# Evaluation

> 1.    add functionality for error messages and return when entering characters into inappropriate spaces to prevent crashes
> 2.    adapt it into a mobile app for visual improvements and ease of use for all users