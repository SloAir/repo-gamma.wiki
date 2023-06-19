## PROJECT/REPO GOALS:
The primary objective of this project/repository is to develop a custom Backus-Naur Form (BNF) language and implement a transformation process that converts the inputted BNF language into the GeoJSON format. The purpose of this transformation is to facilitate the visualization of various objects, such as aircraft and airports, on a map specifically for the region of Slovenia.

## Intended Use
This project provides a tool for transforming user-inputted strings into GeoJSON format, enabling the display of different objects on a map. Additionally, the program includes a validation mechanism to ensure that the inputted strings adhere to the correct syntax.

## Product Scope
The repository supports following funtionalities:
- Scanner: This component verifies the correctness of symbols within the inputted strings
- Parser: The parser component ensures that the strings are correctly formatted according to the defined grammar rules
- Transformation to GeoJSON: This process converts the validated BNF language strings into the GeoJSON format

## 1 Installation
To use the code, you need to have the following installed:

### 1.1 Dava Development Kit (JDK)
Since the code is implemented in Java, it is necessary to have the JDK installed on your system. You can obtain the latest version of the JDK from the Oracle website or use a package manager suitable for your operating system.

### 1.2 Kotlin Compiler
The code employs Kotlin syntax, so it is essential to have the Kotlin compiler installed. You can install the Kotlin compiler by following the instructions provided on the official Kotlin website.

Once you have the JDK and Kotlin compiler installed, you can compile and run the code using a Java or Kotlin development environment such as IntelliJ IDEA, Eclipse, or Android Studio. Ensure that you set up a project, create the required source files, and copy the code into your project files.

### 1.3 Dependencies
The project uses the following dependecies:
- Kotlin Multiplatform Plugin: This plugin enables the building of multiplatform projects
- Compose Plugin: The Compose plugin provides support for constructing Compose applications
- Compose Desktop Dependency: The dependency org.jetbrains.compose.desktop.currentOs is necessary to access Compose Desktop functionalities
- JDK 11: The code specifies JDK 11 as the target JVM requirement

## 2 Usage
To use the code, follow the steps outlined below:

Locate the main function in the code.
Within the main function, you will find a placeholder string. Replace this string with the desired input string that you want to check.
Save the file after making the necessary changes.
Here's an example:
```Kotlin
fun main() {
    val inputString = "country \"Slovenia\" { ... }" // Replace this string with your desired input
    // Rest of the code
}
```
Replace "country \"Slovenia\" { ... }" with the BNF language string you want to validate and transform into GeoJSON format.

After updating the input string, you can proceed to compile and run the code using your preferred Java or Kotlin development environment, such as IntelliJ IDEA, Eclipse, or Android Studio. Ensure that you have set up a project, created the required source files, and copied the code into your project files.

Once the program is executed, it will validate the input string against the defined grammar rules and generate the corresponding GeoJSON output.

Please note that it is essential to provide a properly formatted BNF language string as input for the code to function correctly. Ensure that the input adheres to the specified syntax rules and includes the necessary elements for the desired visualization on the map.

Feel free to modify the code and incorporate any additional functionality or error handling as per your requirements.

### 2.1 BNF
The provided BNF code represents the markup language used within the program. It specifies the symbols, keywords, and the required structure of the inputted strings. The BNF code serves as a reference for understanding the language's syntax.
```bnf
START ::= COUNTRY

//točke
POINT ::= point ( UNARY , UNARY )
UNARY ::= plus PRIMARY | minus PRIMARY | PRIMARY
PRIMARY ::= int | double |( UNARY )

//if
IF ::= if ( UNARY LOGIC UNARY ) { CODES } ELSE
ELSE ::= else { CODES } | ε
CODES ::= ALL_ELEMENTS CODE
CODE ::= CODES | ε

//logic
LOGIC ::= == | <= | >= | > | < | !=

//izris
BOX ::= box ( POINT , POINT )
CIRCLE ::= circle ( POINT , UNARY )
LINE ::= line ( POINT , POINT )

//city
CITY ::= city string { CITY_ELEMENTS }
CITY_ELEMENTS ::= ELEMENTS_INSIDE_CITY CITY_ELEMENT
CITY_ELEMENT ::= CITY_ELEMENTS | ε

//airport
AIRPORT ::= airport string { AIRPORT_ELEMENTS }
AIRPORT_ELEMENTS ::= ELEMENTS_INSIDE_AIRPORT AIRPORT_ELEMENT
AIRPORT_ELEMENT ::= AIRPORT_ELEMENTS | ε

//building
BUILDING ::= building string { BOX }

//terminal
TERMINAL ::= terminal string { TERMINAL_ELEMENTS }
TERMINAL_ELEMENTS ::= ELEMENTS_INSIDE_TERMINAL TERMINAL_ELEMENT
TERMINAL_ELEMENT ::= TERMINAL_ELEMENTS | ε

//runway
RUNWAY ::= runway string { LINE }

//gate
GATE ::= gate string { CIRCLE }

//country
COUNTRY ::= country string { COUNTRY_ELEMENTS }
COUNTRY_ELEMENTS ::= ELEMENTS_INSIDE_COUNTRY COUNTRY_ELEMENT
COUNTRY_ELEMENT ::= COUNTRY_ELEMENTS | ε

//airplane
AIRPLANE ::= airplane string { POINT }

//elementi
ELEMENTS_INSIDE_COUNTRY ::= CITY | AIRPLANE | IF
ELEMENTS_INSIDE_CITY ::= AIRPORT | BUILDING | IF
ELEMENTS_INSIDE_AIRPORT ::=  BUILDING | TERMINAL | RUNWAY | IF
ELEMENTS_INSIDE_TERMINAL ::= GATE | IF
ALL_ELEMENTS ::= CITY | AIRPLANE | AIRPORT | BUILDING | TERMINAL | RUNWAY | GATE | IF
```

### 2.2 Lexical Analyzer (Scanner)
The lexical analyzer, also known as the scanner, is responsible for examining the inputted strings and verifying the correctness of each symbol and keyword. The scanner detects any invalid symbols or keywords and reports them as errors. The valid symbols and keywords are defined by the BNF language grammar. Here are the symbols and keywords recognized by the scanner:

#### 2.2.1 Symbols:
These are all the symbols that are recognized:
- Double and Int are also recohnized: the INT is any round  number and doube is any decimal number
- '(' and ')': Parentheses used for grouping expressions
- '{' and '}': Curly braces used for defining blocks of code
- ',': Comma used to separate values or arguments
- '+' and '-': Plus and minus symbols used for numerical operations.
- '==', '<=', '>=', '>', '<', and '!=': Comparison operators used for logical expressions
- 'double': Represents a decimal number
- 'int': Represents an integer number
- 'string': Represents a name

The 'double', 'int' and 'string' are not keyword vut rather token types representing numbers and strings in the BNF language. These tokens are used to specify values in the input strings.

#### 2.2.2 Keywords:
These are all the keywords that are recognized:

- 'point', 'plus', 'minus', 'int', 'double', 'if', 'else', 'box', 'circle', 'line', 'city', 'airport', 'building', 'terminal', 'runway', 'gate', 'country', 'airplane'

### 2.3 Syntactic Analyzer (Parser)
The parser component processes the tokens produced by the scanner and checks their compliance with the defined grammar rules. It constructs a parse tree or abstract syntax tree based on the tokens. The parser ensures that the inputted strings are correctly formatted according to the specified grammar. Here is an example of an inputted string and how it should be structured:

```Example:
country "Slovenia" {
    airplane "delta"{
        point ( 4 , 4 )
    }
    airplane "alfa" {
        point ( 8 , 8 )
    }
    city "Ljubljana" {
        airport "Ljubljanaairport" {
            building "pickup" {
                box ( point ( 46 , 13 ) , point ( 45 , 16 ) )
            }
            building "dropoff" {
                box ( point ( 1 , 1 ) , point ( 2 , 2 ) )
            }
            building "checkin" {
                box ( point ( 3 , 3 ) , point ( 4 , 4 ) )
            }
            building "store" {
                box ( point ( 6 , 3 ) , point ( 8 , 4 ) )
            }
            terminal "TerminalA" {
                gate "Aone" {
                    circle ( point ( 1 , 1 ) , 0.5 )
                }
                gate "Awto" {
                    circle ( point ( 7 , 6 ) , 1 )
                }
            }
            terminal "TerminalB" {
                gate "Bone" {
                    circle ( point ( 19 , 12 ) , 1 )
                }
                gate "Btwo" {
                    circle ( point ( 7 , 6 ) , 1 )
                }
            }
            runway "RunwayA" {
                line ( point ( -10 , 4 ) , point ( -80 , 4 ) )
            }
        }
    }
    city "Maribor" {
        airport "Mariborairport" {
            building "pickup" {
                box ( point ( 2 , 1 ) , point ( 3 , 4 ) )
            }
            building "dropoff" {
                box ( point ( 2 , 3 ) , point ( 4 , 5 ) )
            }
            building "checkin" {
                box ( point ( 1 , 5 ) , point ( 2 , 4 ) )
            }
            building "store" {
                box ( point ( 3 , 4 ) , point ( -5 , -4 ) )
            }
            terminal "TerminalA" {
                gate "Aone" {
                    circle ( point ( 6 , 2 ) , 0.5 )
                }
                gate "Atwo" {
                    circle ( point ( 7 , -6 ) , 1 )
                }
            }
        }
    }
}
```
### 2.4 GeoJSON Transformation
The transformation process converts the validated BNF language strings into the GeoJSON format. This enables the visualization of various objects, such as aircraft and airports, on a map specifically designed for the region of Slovenia. The GeoJSON format is a standard for encoding geographical data structures based on the JavaScript Object Notation (JSON) format.

During the transformation, the program analyzes the parsed BNF language and generates corresponding GeoJSON objects. The specific mapping rules for each BNF element to GeoJSON are as follows:

- 'airplane' elements are transformed into GeoJSON Point features, representing the coordinates of the aircraft.
- 'city' elements are transformed into GeoJSON Feature objects
- 'airport' elements are transformed into GeoJSON Feature objects 
- 'building' elements are transformed into GeoJSON Feature objects with Polygon geometry, representing the boundaries of the building.
- 'terminal' elements are transformed into GeoJSON Feature objects with Polygon geometry, representing the boundaries of the terminal.
- 'runway' elements are transformed into GeoJSON Feature objects with LineString geometry, representing the path of the runway.
- 'gate' elements are transformed into GeoJSON Feature objects with Point geometry, representing the location of the gate.

## 3. Exapmle of use
First, you need to write a correctly written text. You can refer to the BNF (Backus-Naur Form) given above to help you. For this example, I will use the following string:
```Example string
country "sanmarion" {
    city "sanmarino" {
        airport "sanmarinoairport" {
            building "pickup" {
                box ( point ( 3 , 5 ) , point ( 8 , 9 ) )
            }
            building "dropoff" {
                box ( point ( 1 , 1 ) , point ( 2 , 2 ) )
            }
            building "checkin" {
                box ( point ( 3 , 3 ) , point ( 4 , 4 ) )
            }
            building "store" {
                box ( point ( 6 , 3 ) , point ( 8 , 4 ) )
            }
            terminal "terminalS" {
                gate "Aone" {
                    circle ( point ( 1 , 1 ) , 0.5 )
                }
                gate "Atwo" {
                    circle ( point ( 1 , 1 ) , 0.5 )
                }
            }
        }
    }
}
```
Once you have written your string of objects representing airplanes and the airport you want to be shown on a map, put the string into the variable named "inputString," which is located in the main function of the program. Simply replace the string already inputted there with your own.
![image](https://github.com/SloAir/repo-gamma/assets/131044949/59f7cdc4-ecbd-4d73-87d3-acde52c69ab0)

After that, build and run the program. The program will output whether the string is correctly written. If it is, it will also output a string in GeoJSON format. You can then copy this string and paste it into a website that can display the objects on a map, similar to the one shown in the image.
![image](https://github.com/SloAir/repo-gamma/assets/131044949/2cf8e8ec-d11f-4b5a-adc1-0c8796e428fd)




## Definitions and Acronyms:
- BNF: Backus-Naur Form, a notation used to describe the syntax of programming languages or other formal grammars.
- GeoJSON: A format for encoding geographical data structures based on the JavaScript Object Notation (JSON) format.
- Scanner: A component responsible for breaking down the inputted string into individual tokens or lexemes.
- Parser: A component that analyzes the tokens produced by the scanner according to the defined grammar rules, creating a parse tree or abstract syntax tree.
