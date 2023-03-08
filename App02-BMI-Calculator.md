# App02: Body Mass Index Calculator

## Description

Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:

1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)

1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
4. BMI = (weight in kg) / (height in metres)2
5. Outputs the WHO (World Health Organisation) weight status as illustrated below

##Advanced Features (75%)

1. Allows users a choice of imperial units or metric units
2. Imperial Units: weight in stones and pounds, height in feet and inches
3. Metric Units: weight in Kilograms, height in metres
4. Calculates and displays their BMI value in imperial or metric.
5. BMI = (weight in kg) / (height in metres)2
6. BMI = (weight in pounds) x 703 / (height in inches)2
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![BMI Classification Imperial](https://user-images.githubusercontent.com/114756077/223282250-c4afd20c-1581-4baf-a94d-b2a463412ae8.png)

## Outstanding Features (85%)

1. A Mobile Phone App version of the calculator or
2. Adding adjustments for BAME, and Children

## Design

### UML Activity Diagram
The student should add an activity diagram here summarising the program activities

### UML Class Diagram (10 Marks)
The student should add a full class diagram here

## Testing

### Console Screen Shots

_The student should add one or more example screen shot(s) here which shows the application from start to finish_

1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups

![Overweight](https://user-images.githubusercontent.com/114756077/223716319-2673b7ee-876d-4300-85c6-dea281556cb5.png)

![Healthy](https://user-images.githubusercontent.com/114756077/223716320-5a06e0c8-ccd8-48fb-93fd-5892f2651e70.png)

![Screenshot 2023-03-06 232325](https://user-images.githubusercontent.com/114756077/223282097-ce788060-c4c9-49b7-a338-40030e9e2d63.png)

## Erroneous input responses

![Invalid Weight and Height Test](https://user-images.githubusercontent.com/114756077/223720455-a52daacc-4e43-44fd-b4b2-0e6c7d813119.png)

### Web Screen Shots

Please replace or remove these web example screen shots

## BMI Chart Used

![BMI_Chart](https://user-images.githubusercontent.com/114756077/223282063-ca7dd8d1-78fe-4c20-b4c2-87dd59ca75b7.jpg)

### Black Box OR Unit Tests

Metric Units
| Test No. | Proposed Test | Data entered | Expected Result | Actual Result | Comments |
| :---:   | :---: | :---: | :---:   | :---: | :---: |
| 01| Underweight min | height = 1.625, weight = 45.5 | BMI = 17 | 17  |  |
| 02| Underweight max | height = 1.625, weight = 47.1 | BMI = 18 | 18  |  |
| 03| Healthy min     | height = 1.524, weight = 45.5 | BMI = 19 | 19  |  |
| 04| Healthy max     | height = 1.524, weight = 56.8 | BMI = 24 | 24  |  |
| 05| overweight min  | height = 1.524, weight = 59.1 | BMI = 25 | 25  |  |
| 06| overweight max  | height = 1.524, weight = 68.2 | BMI = 29 | 29  |  |

Imperial Units
| Test No. | Proposed Test | Data entered | Expected Result | Actual Result | Comments |
| :---:   | :---: | :---: | :---:   | :---: | :---: |
| 01| Underweight min | height = 5"4, weight = 100  | BMI = 17 | 17  |  |
| 02| Underweight max | height = 5"4, weight = 105  | BMI = 18 | 18  |  |
| 03| Healthy min     | height = 5"0, weight = 100  | BMI = 19 | 19  |  |
| 04| Healthy max     | height = 5"0, weight = 125  | BMI = 24 | 24  |  |
| 05| overweight min  | height = 5"0, weight = 130  | BMI = 25 | 25  |  |
| 06| overweight max  | height = 5"0, weight = 150  | BMI = 29 | 29  |  |

_The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests
Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests. This must be shared if working as pair programmers_

Evaluation

_The student should add five limitations or useful extensions that could be added to the application_

1. Adding a web page.
2. Factoring in age, ethnicity and gender into the bmi calculations








